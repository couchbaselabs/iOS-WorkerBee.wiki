##CBL-iOS

SQLite

|Test                    |Parameters                       |1.2.1 (ms)|1.3.0 (ms)|
|------------------------|---------------------------------|----------|----------|
|Test01_CreateDocs       |dz=1000, nd=1000                 |318       |267       |
|Test02_CreateDocsNoTrans|dz=1000, nd=1000                 |1065      |1032      |
|Test03_ReadDocs         |dz=1000, nd=1000                 |107       |103       |
|Test04_CreateAttachments|az=500000, nd=100                |1318      |1364      |
|Test05_ReadAttachments  |az=500000, nd=100                |336       |321       |
|Test06_PushReplication  |dz=1000, az=0, nd=1000           |1077      |1121      |
|Test07_PullReplication  |dz=1000, az=0, nd=1000           |1288      |943       |
|Test08_DocRevisions     |dz=100, nu=25                    |23232     |22923     |
|Test09_LoadDB           |dz=1000, nu=1000, nr=5           |99        |93        |
|Test10_DeleteDB         |dz=1000, nd=1000                 |59        |45        |
|Test11_DeleteDocs       |dz=1000, nd=1000                 |8908      |8830      |
|Test12_IndexView        |nd=1000                          |55        |62        |
|Test13_QueryView        |nd=1000                          |18        |17        |
|Test14_ReduceView       |nd=1000                          |12        |11        |
|Test15_AllDocsQuery     |dz=1000, nd=1000                 |13        |15        |
|Test16_CompactDB        |dz=1000, az=100000, na=1, nrev=25|6621      |1671      |

ForestDB

|Test                    |Parameters                       |1.2.1 (ms)|1.3.0 (ms)|
|------------------------|---------------------------------|----------|----------|
|Test01_CreateDocs       |dz=1000, nd=1000                 |182       |192       |
|Test02_CreateDocsNoTrans|dz=1000, nd=1000                 |3821      |3589      |
|Test03_ReadDocs         |dz=1000, nd=1000                 |58        |50        |
|Test04_CreateAttachments|az=500000, nd=100                |1351      |1253      |
|Test05_ReadAttachments  |az=500000, nd=100                |228       |345       |
|Test06_PushReplication  |dz=1000, az=0, nd=1000           |1415      |1029      |
|Test07_PullReplication  |dz=1000, az=0, nd=1000           |829       |694       |
|Test08_DocRevisions     |dz=100, nu=25                    |8554      |8838      |
|Test09_LoadDB           |dz=1000, nu=1000, nr=5           |89        |90        |
|Test10_DeleteDB         |dz=1000, nd=1000                 |4         |6         |
|Test11_DeleteDocs       |dz=1000, nd=1000                 |3417      |3569      |
|Test12_IndexView        |nd=1000                          |74        |77        |
|Test13_QueryView        |nd=1000                          |13        |14        |
|Test14_ReduceView       |nd=1000                          |10        |10        |
|Test15_AllDocsQuery     |dz=1000, nd=1000                 |14        |12        |
|Test16_CompactDB        |dz=1000, az=100000, na=1, nrev=25|697       |705       |

###Note
- All tests ran on an iPhone 6 device with iOS 9.3.2

## CBL Android

|Test                    |Parameters                       |1.2.1 (ms)|1.3.0 (ms)|
|------------------------|---------------------------------|----------|----------|
|Test01_CreateDocs       |dz=1000, nd=1000                 |318       |799       |
|Test02_CreateDocsNoTrans|dz=1000, nd=1000                 |1065      |4739      |
|Test03_ReadDocs         |dz=1000, nd=1000                 |107       |449       |
|Test04_CreateAttachments|az=500000, nd=100                |1318      |1122      |
|Test05_ReadAttachments  |az=500000, nd=100                |336       |507       |
|Test06_PushReplication  |dz=1000, az=0, nd=1000           |1077      |1421      |
|Test07_PullReplication  |dz=1000, az=0, nd=1000           |1288      |1206      |
|Test08_DocRevisions     |dz=100, nu=25                    |23232     |24367     |
|Test09_LoadDB           |dz=1000, nu=1000, nr=5           |99        |54        |
|Test10_DeleteDB         |dz=1000, nd=1000                 |59        |10        |
|Test11_DeleteDocs       |dz=1000, nd=1000                 |8908      |8893      |
|Test12_IndexView        |nd=1000                          |55        |298       |
|Test13_QueryView        |nd=1000                          |18        |51        |
|Test14_ReduceView       |nd=1000                          |12        |31        |
|Test15_AllDocsQuery     |dz=1000, nd=1000                 |13        |30        |
|Test16_CompactDB        |dz=1000, az=100000, na=1, nrev=25|6621      |1255      |

ForestDB

|Test                    |Parameters                       |1.2.1 (ms)|1.3.0 (ms)|
|------------------------|---------------------------------|----------|----------|
|Test01_CreateDocs       |dz=1000, nd=1000                 |182       |383       |
|Test02_CreateDocsNoTrans|dz=1000, nd=1000                 |3821      |5500      |
|Test03_ReadDocs         |dz=1000, nd=1000                 |58        |191       |
|Test04_CreateAttachments|az=500000, nd=100                |1351      |1050      |
|Test05_ReadAttachments  |az=500000, nd=100                |228       |434       |
|Test06_PushReplication  |dz=1000, az=0, nd=1000           |1415      |1241      |
|Test07_PullReplication  |dz=1000, az=0, nd=1000           |829       |1244      |
|Test08_DocRevisions     |dz=100, nu=25                    |8554      |11065     |
|Test09_LoadDB           |dz=1000, nu=1000, nr=5           |89        |193       |
|Test10_DeleteDB         |dz=1000, nd=1000                 |4         |3         |
|Test11_DeleteDocs       |dz=1000, nd=1000                 |3417      |5050      |
|Test12_IndexView        |nd=1000                          |74        |198       |
|Test13_QueryView        |nd=1000                          |13        |33        |
|Test14_ReduceView       |nd=1000                          |10        |53        |
|Test15_AllDocsQuery     |dz=1000, nd=1000                 |14        |41        |
|Test16_CompactDB        |dz=1000, az=100000, na=1, nrev=25|697       |415       |

###Note
- All tests ran on an Nexus 6P with Android 6.0.1

###Parameters
- dz=doc size
- nd=number of docs
- az=attachment size
- na=number of attachments per doc
- nrev = number of revisions per doc
- nr=number of test rounds
- nu=number of updates
