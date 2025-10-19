### 1. Raw MIMIC-IV Data Ingestion Patterns

#### Pattern A: Core Patient Demographics
**Location:** `utils/hosp_preprocess_util.py:14-21`
```python
# CURRENT FILE ACCESS PATTERN:
def read_patients_table(mimic4_path):
    pats = dataframe_from_csv(os.path.join(mimic4_path, 'core/patients.csv.gz'))
    pats = pats.reset_index()
    pats = pats[['subject_id', 'gender','dod','anchor_age','anchor_year']]
    pats['yob']= pats['anchor_year'] - pats['anchor_age']
    pats.dod = pd.to_datetime(pats.dod)
    return pats
```

**DuckDB Replacement:**
```python
# CREATE TABLE: 
# CREATE TABLE patients AS SELECT * FROM read_csv_auto('mimiciv/*/core/patients.csv.gz');

def read_patients_table(conn):
    return conn.execute("""
        SELECT subject_id, gender, dod, anchor_age, anchor_year,
               (anchor_year - anchor_age) as yob,
               CAST(dod AS TIMESTAMP) as dod
        FROM patients
    """).df()
```

#### Pattern B: Hospital Admissions
**Location:** `utils/hosp_preprocess_util.py:24-31`
```python
# CURRENT FILE ACCESS PATTERN:
def read_admissions_table(mimic4_path):
    admits = dataframe_from_csv(os.path.join(mimic4_path, 'core/admissions.csv.gz'))
    admits=admits.reset_index()
    admits = admits[['subject_id', 'hadm_id', 'admittime', 'dischtime', 'deathtime', 'ethnicity']]
    admits.admittime = pd.to_datetime(admits.admittime)
    admits.dischtime = pd.to_datetime(admits.dischtime)
    admits.deathtime = pd.to_datetime(admits.deathtime)
    return admits
```

**DuckDB Replacement:**
```python
def read_admissions_table(conn):
    return conn.execute("""
        SELECT subject_id, hadm_id, 
               CAST(admittime AS TIMESTAMP) as admittime,
               CAST(dischtime AS TIMESTAMP) as dischtime,
               CAST(deathtime AS TIMESTAMP) as deathtime,
               ethnicity
        FROM admissions
    """).df()
```

#### Pattern C: ICU Stays
**Location:** `utils/hosp_preprocess_util.py:34-38`
```python
# CURRENT FILE ACCESS PATTERN:
def read_icustays_table(mimic4_path):
    stays = dataframe_from_csv(os.path.join(mimic4_path, 'icu/icustays.csv.gz'))
    stays.intime = pd.to_datetime(stays.intime)
    stays.outtime = pd.to_datetime(stays.outtime)
    return stays
```

**DuckDB Replacement:**
```python
def read_icustays_table(conn):
    return conn.execute("""
        SELECT *, 
               CAST(intime AS TIMESTAMP) as intime,
               CAST(outtime AS TIMESTAMP) as outtime
        FROM icustays
    """).df()
```

### 2. **CRITICAL: Chunked Large File Processing Patterns**

#### Pattern D: Lab Events Chunked Processing (Memory Critical)
**Location:** `utils/hosp_preprocess_util.py:295-327`
```python
# CURRENT CHUNKED ACCESS PATTERN:
def preproc_labs(dataset_path, cohort_path, version_path, time_col, dtypes=None, usecols=None):
    chunksize = 10000000  # 10M rows per chunk
    for chunk in tqdm(pd.read_csv(dataset_path, compression='gzip', usecols=usecols, 
                                  dtype=dtypes, parse_dates=[time_col], chunksize=chunksize)):
        chunk = chunk.dropna(subset=['valuenum'])
        chunk['valueuom'] = chunk['valueuom'].fillna(0)
        chunk = chunk[chunk['subject_id'].isin(cohort['subject_id'].unique())]
        
        # Complex imputation logic for missing hadm_ids
        chunkna = chunk[chunk['hadm_id'].isna()]
        chunk = chunk[chunk['hadm_id'].notnull()]
        chunkna = impute_hadm_ids(chunkna, adm)
        chunk = chunk.append(chunkna, ignore_index=True)
        
        # Time calculations
        chunk = chunk.merge(cohort[['hadm_id', 'admittime','dischtime']], 
                           how='inner', left_on='hadm_id', right_on='hadm_id')
        chunk['lab_time_from_admit'] = chunk['charttime'] - chunk['admittime']
        
        if df_cohort.empty:
            df_cohort = chunk
        else:
            df_cohort = df_cohort.append(chunk, ignore_index=True)
```

**DuckDB Replacement with Streaming/Chunking:**
```python
def preproc_labs(conn, cohort_name, version_path):
    # Step 1: Create temporary view with chunked processing
    conn.execute(f"""
        CREATE TEMPORARY TABLE temp_labs AS
        WITH cohort_subjects AS (
            SELECT DISTINCT subject_id FROM cohorts WHERE cohort_name = '{cohort_name}'
        ),
        chunked_labs AS (
            SELECT l.*, c.admittime, c.dischtime
            FROM labevents l
            JOIN cohorts c ON l.hadm_id = c.hadm_id
            WHERE l.subject_id IN (SELECT subject_id FROM cohort_subjects)
            AND l.valuenum IS NOT NULL
        )
        SELECT *,
               COALESCE(valueuom, '0') as valueuom_filled,
               (charttime - admittime) as lab_time_from_admit
        FROM chunked_labs
    """)
    
    # Step 2: Process in streaming fashion using DuckDB's efficient memory management
    return conn.execute("""
        SELECT * FROM temp_labs 
        WHERE lab_time_from_admit >= INTERVAL '0' SECOND
    """).df()
```

#### Pattern E: ICU Chart Events Chunked Processing
**Location:** `model/data_generation_icu.py:115-126`
```python
# CURRENT CHUNKED ACCESS PATTERN:
def generate_chart(self):
    chunksize = 5000000  # 5M rows per chunk
    final = pd.DataFrame()
    for chart in tqdm(pd.read_csv("./data/features/preproc_chart_icu.csv.gz", 
                                  compression='gzip', header=0, index_col=None, chunksize=chunksize)):
        chart = chart[chart['stay_id'].isin(self.data['stay_id'])]
        chart[['start_days', 'dummy','start_hours']] = chart['event_time_from_admit'].str.split(' ', -1, expand=True)
        chart[['start_hours','min','sec']] = chart['start_hours'].str.split(':', -1, expand=True)
        chart['start_time'] = pd.to_numeric(chart['start_days'])*24 + pd.to_numeric(chart['start_hours'])
        chart = chart[chart['start_time'] >= 0]
        
        # Remove events after discharge
        chart = pd.merge(chart, self.data[['stay_id','los']], on='stay_id', how='left')
        chart = chart[chart['start_time'] <= chart['los']]
        final = final.append(chart, ignore_index=True)
```

**DuckDB Replacement with Efficient Streaming:**
```python
def generate_chart(self):
    stay_ids = tuple(self.data['stay_id'].tolist())
    
    # DuckDB handles large data efficiently without manual chunking
    chart = self.conn.execute(f"""
        WITH chart_data AS (
            SELECT c.*, d.los,
                   EXTRACT(EPOCH FROM c.event_time_from_admit)/3600 as start_time
            FROM preproc_chart_icu c
            JOIN cohort_data d ON c.stay_id = d.stay_id
            WHERE c.stay_id IN {stay_ids}
        )
        SELECT * FROM chart_data 
        WHERE start_time >= 0 AND start_time <= los
    """).df()
    
    return chart
```

#### Pattern F: Parallel Patient Data Imputation
**Location:** `utils/labs_preprocess_util.py:107-126`
```python
# CURRENT PARALLEL CHUNKING PATTERN:
def impute_hadm_ids(lab_table, adm):
    lab_size = lab_table.shape[0]
    chunks = 100  # Split into 100 chunks
    tab_size = lab_size // chunks
    lab_table_chunks = []
    
    for i in range(chunks):
        st, en = i * tab_size, (i + 1) * tab_size
        lab_table_chunks.append(lab_table[st:en])
    
    if lab_size - chunks * tab_size > 0:
        lab_table_chunks.append(lab_table[chunks * tab_size:])
    
    del lab_table  # Free memory
    
    with Pool(8) as p:
        p.map(impute_missing_hadm_ids_w_lookup, lab_table_chunks)
```

**DuckDB Replacement with Window Functions:**
```python
def impute_hadm_ids(conn, lab_table_name, adm_table_name):
    # DuckDB can handle this with window functions and joins efficiently
    conn.execute(f"""
        UPDATE {lab_table_name} 
        SET hadm_id = COALESCE(
            hadm_id,
            (SELECT a.hadm_id 
             FROM {adm_table_name} a 
             WHERE a.subject_id = {lab_table_name}.subject_id 
             AND {lab_table_name}.charttime BETWEEN a.admittime AND a.dischtime
             ORDER BY ABS(EXTRACT(EPOCH FROM ({lab_table_name}.charttime - a.admittime)))
             LIMIT 1)
        )
        WHERE hadm_id IS NULL
    """)
```

### 3. Processed Feature Data Access Patterns

#### Pattern G: Dynamic Cohort Loading
**Location:** `model/data_generation.py:58-68`
```python
# CURRENT FILE ACCESS PATTERN:
def generate_adm(self):
    data = pd.read_csv(f"./data/cohort/{self.cohort_output}.csv.gz", compression='gzip', header=0, index_col=None)
    data['admittime'] = pd.to_datetime(data['admittime'])
    data['dischtime'] = pd.to_datetime(data['dischtime'])
    data['los'] = pd.to_timedelta(data['dischtime']-data['admittime'], unit='h')
    data['los'] = data['los'].astype(str)
    data[['days', 'dummy','hours']] = data['los'].str.split(' ', -1, expand=True)
    data[['hours','min','sec']] = data['hours'].str.split(':', -1, expand=True)
    data['los'] = pd.to_numeric(data['days'])*24 + pd.to_numeric(data['hours'])
    data = data.drop(columns=['days', 'dummy','hours','min','sec'])
    data = data[data['los'] > 0]
```

**DuckDB Replacement:**
```python
def generate_adm(self):
    data = self.conn.execute(f"""
        SELECT *,
               CAST(admittime AS TIMESTAMP) as admittime,
               CAST(dischtime AS TIMESTAMP) as dischtime,
               EXTRACT(EPOCH FROM (dischtime - admittime))/3600 as los_hours
        FROM cohort_main 
        WHERE cohort_name = '{self.cohort_output}' AND los_hours > 0
    """).df()
```

#### Pattern H: Preprocessed Features with Filtering
**Location:** `model/data_generation.py:72-76`
```python
# CURRENT FILE ACCESS PATTERN:
def generate_cond(self):
    cond = pd.read_csv("./data/features/preproc_diag.csv.gz", compression='gzip', header=0, index_col=None)
    cond = cond[cond['hadm_id'].isin(self.data['hadm_id'])]
    cond_per_adm = cond.groupby('hadm_id').size().max()
    self.cond, self.cond_per_adm = cond, cond_per_adm
```

**DuckDB Replacement:**
```python
def generate_cond(self):
    hadm_ids = tuple(self.data['hadm_id'].tolist())
    cond = self.conn.execute(f"""
        SELECT * FROM preproc_diag 
        WHERE hadm_id IN {hadm_ids}
    """).df()
    
    cond_per_adm = self.conn.execute(f"""
        SELECT MAX(cnt) as max_cond_per_adm 
        FROM (SELECT hadm_id, COUNT(*) as cnt 
              FROM preproc_diag 
              WHERE hadm_id IN {hadm_ids}
              GROUP BY hadm_id)
    """).fetchone()[0]
```

### 4. Individual Patient File Access Patterns

#### Pattern I: Per-Patient Training Data Files
**Location:** `model/dl_train.py:288-335`
```python
# CURRENT FILE ACCESS PATTERN (THOUSANDS OF FILES):
def getXY(self, ids, labels):
    for sample in ids:
        dyn = pd.read_csv('./data/csv/'+str(sample)+'/dynamic.csv', header=[0,1])
        stat = pd.read_csv('./data/csv/'+str(sample)+'/static.csv', header=[0,1])
        demo = pd.read_csv('./data/csv/'+str(sample)+'/demo.csv', header=0)
        # Process each patient's data...
```

**DuckDB Replacement (Consolidated Tables):**
```python
# CREATE CONSOLIDATED TABLES:
# CREATE TABLE patient_dynamic (patient_id, feature_name, time_step, value);
# CREATE TABLE patient_static (patient_id, feature_name, value);
# CREATE TABLE patient_demo (patient_id, age, gender, ethnicity, insurance);

def getXY(self, ids, labels):
    # Single query instead of thousands of file reads
    patient_data = self.conn.execute(f"""
        SELECT 
            d.patient_id,
            d.feature_name,
            d.time_step,
            d.value as dynamic_value,
            s.feature_name as static_feature,
            s.value as static_value,
            demo.age, demo.gender, demo.ethnicity, demo.insurance
        FROM patient_dynamic d
        LEFT JOIN patient_static s ON d.patient_id = s.patient_id
        LEFT JOIN patient_demo demo ON d.patient_id = demo.patient_id
        WHERE d.patient_id IN {tuple(ids)}
        ORDER BY d.patient_id, d.time_step
    """).df()
```

### 5. Multi-Version Path Access Patterns

#### Pattern J: Version-Specific File Access
**Location:** `preprocessing/day_intervals_preproc/day_intervals_cohort.py:29-52`
```python
# CURRENT FILE ACCESS PATTERN:
if use_ICU:
    visit = pd.read_csv(mimic4_path + "icu/icustays.csv.gz", compression='gzip', 
                       header=0, index_col=None, parse_dates=[admit_col, disch_col])
    pts = pd.read_csv(mimic4_path + "core/patients.csv.gz", compression='gzip', 
                     header=0, index_col=None, usecols=['subject_id', 'dod'], parse_dates=['dod'])
else:
    visit = pd.read_csv(mimic4_path + "core/admissions.csv.gz", compression='gzip', 
                       header=0, index_col=None, parse_dates=[admit_col, disch_col])
```

**DuckDB Replacement:**
```python
def get_visit_pts(conn, use_ICU, admit_col, disch_col, version):
    if use_ICU:
        visit = conn.execute(f"""
            SELECT *, 
                   CAST({admit_col} AS TIMESTAMP) as {admit_col},
                   CAST({disch_col} AS TIMESTAMP) as {disch_col}
            FROM icustays 
            WHERE version = '{version}'
        """).df()
    else:
        visit = conn.execute(f"""
            SELECT *, 
                   CAST({admit_col} AS TIMESTAMP) as {admit_col},
                   CAST({disch_col} AS TIMESTAMP) as {disch_col},
                   EXTRACT(EPOCH FROM ({disch_col} - {admit_col}))/3600/24 as los
            FROM admissions 
            WHERE version = '{version}'
        """).df()
```

---

## Memory Management and Chunking Strategy

### Current Chunking Requirements

1. **Lab Events**: 10M rows → Memory constraint: ~8GB processing
2. **Chart Events**: 5M rows → Memory constraint: ~4GB processing  
3. **Patient Imputation**: 100 parallel chunks → CPU parallelization
4. **Feature Processing**: Variable chunking → Dynamic memory management

### DuckDB Chunking Strategy

DuckDB provides several advantages for handling large datasets:

#### 1. **Native Streaming Processing**
```python
# Instead of manual chunking:
for chunk in pd.read_csv(file, chunksize=10000000):
    process(chunk)

# DuckDB handles streaming automatically:
result = conn.execute("""
    SELECT * FROM read_csv_auto('large_file.csv.gz')
    WHERE conditions
""").df()
```

#### 2. **Memory-Mapped Processing**
```python
# DuckDB can process larger-than-memory datasets
conn.execute("""
    CREATE TABLE processed_labs AS
    SELECT subject_id, hadm_id, itemid, valuenum,
           (charttime - admittime) as time_from_admit
    FROM read_csv_auto('labevents.csv.gz') l
    JOIN admissions a ON l.hadm_id = a.hadm_id
    WHERE l.valuenum IS NOT NULL
""")
```

#### 3. **Configurable Memory Limits**
```python
# Set memory limits for controlled processing
conn.execute("SET memory_limit='4GB'")
conn.execute("SET threads=8")
```

#### 4. **Batch Processing for Extremely Large Operations**
```python
def process_large_table_in_batches(conn, table_name, batch_size=1000000):
    """For cases where manual batching is still needed"""
    total_rows = conn.execute(f"SELECT COUNT(*) FROM {table_name}").fetchone()[0]
    
    for offset in range(0, total_rows, batch_size):
        batch = conn.execute(f"""
            SELECT * FROM {table_name} 
            LIMIT {batch_size} OFFSET {offset}
        """).df()
        
        # Process batch
        process_batch(batch)
```
