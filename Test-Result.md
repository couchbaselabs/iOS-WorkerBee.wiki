## 1.2.1

SQLite

|Test                    |Parameters                       |1.2.1 (ms)|1.3.0 (ms)|
|------------------------|---------------------------------|----------|----------|
|Test01_CreateDocs       |dz=1000, nd=1000                 |
|Test02_CreateDocsNoTrans|dz=1000, nd=1000                 |
|Test03_ReadDocs         |dz=1000, nd=1000                 |
|Test04_CreateAttachments|az=500000, nd=100                |
|Test05_ReadAttachments  |az=500000, nd=100                |
|Test06_PushReplication  |dz=1000, az=0, nd=1000           |
|Test07_PullReplication  |dz=1000, az=0, nd=1000           |
|Test08_DocRevisions     |dz=100, nu=25                    |
|Test09_LoadDB           |dz=1000, nu=1000, nr=5           |
|Test10_DeleteDB         |dz=1000, nd=1000                 |
|Test11_DeleteDocs       |dz=1000, nd=1000                 |
|Test12_IndexView        |nd=1000                          |
|Test13_QueryView        |nd=1000                          |
|Test14_ReduceView       |nd=1000                          |
|Test15_AllDocsQuery     |dz=1000, nd=1000                 |
|Test16_CompactDB        |dz=1000, az=100000, na=1, nrev=25|

ForestDB

|Test                    |Parameters                       |1.2.1 (ms)|1.3.0 (ms)|
|------------------------|---------------------------------|----------|----------|
|Test01_CreateDocs       |dz=1000, nd=1000                 |
|Test02_CreateDocsNoTrans|dz=1000, nd=1000                 |
|Test03_ReadDocs         |dz=1000, nd=1000                 |
|Test04_CreateAttachments|az=500000, nd=100                |
|Test05_ReadAttachments  |az=500000, nd=100                |
|Test06_PushReplication  |dz=1000, az=0, nd=1000           |
|Test07_PullReplication  |dz=1000, az=0, nd=1000           |
|Test08_DocRevisions     |dz=100, nu=25                    |
|Test09_LoadDB           |dz=1000, nu=1000, nr=5           |
|Test10_DeleteDB         |dz=1000, nd=1000                 |
|Test11_DeleteDocs       |dz=1000, nd=1000                 |
|Test12_IndexView        |nd=1000                          |
|Test13_QueryView        |nd=1000                          |
|Test14_ReduceView       |nd=1000                          |
|Test15_AllDocsQuery     |dz=1000, nd=1000                 |
|Test16_CompactDB        |dz=1000, az=100000, na=1, nrev=25|