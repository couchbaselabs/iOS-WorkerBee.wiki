#CBL-iOS

SQLite

|Test                    |Parameters                       |1.2.1 (ms)|1.3.0-56 (ms)|1.3.1-5 (ms)|
|------------------------|---------------------------------|----------|-------------|------------|
|Test01_CreateDocs       |dz=1000, nd=1000                 |318       |262          |260         |
|Test02_CreateDocsNoTrans|dz=1000, nd=1000                 |1065      |1020         |1059        |
|Test03_ReadDocs         |dz=1000, nd=1000                 |107       |97           |98          |
|Test04_CreateAttachments|az=500000, nd=100                |1318      |1236         |1280        |
|Test05_ReadAttachments  |az=500000, nd=100                |336       |306          |327         |
|Test06_PushReplication  |dz=1000, az=0, nd=1000           |1077      |880          |835         |
|Test07_PullReplication  |dz=1000, az=0, nd=1000           |1288      |1214         |1051        |
|Test08_DocRevisions     |dz=100, nu=25                    |23232     |23923        |22576       |
|Test09_LoadDB           |dz=1000, nu=1000, nr=5           |99        |93           |95          |
|Test10_DeleteDB         |dz=1000, nd=1000                 |59        |45           |46          |
|Test11_DeleteDocs       |dz=1000, nd=1000                 |8908      |9007         |8810        |
|Test12_IndexView        |nd=1000                          |55        |62           |62          |
|Test13_QueryView        |nd=1000                          |18        |17           |18          |
|Test14_ReduceView       |nd=1000                          |12        |11           |12          |
|Test15_AllDocsQuery     |dz=1000, nd=1000                 |13        |14           |14          |
|Test16_CompactDB        |dz=1000, az=100000, na=1, nrev=25|6621      |1919         |1596        |

ForestDB

|Test                    |Parameters                       |1.2.1 (ms)|1.3.0-56 (ms)|1.3.1-5 (ms)|
|------------------------|---------------------------------|----------|-------------|------------|
|Test01_CreateDocs       |dz=1000, nd=1000                 |182       |196          |198         |
|Test02_CreateDocsNoTrans|dz=1000, nd=1000                 |3821      |3882         |3910        |
|Test03_ReadDocs         |dz=1000, nd=1000                 |58        |50           |47          |
|Test04_CreateAttachments|az=500000, nd=100                |1351      |1183         |1198        |
|Test05_ReadAttachments  |az=500000, nd=100                |228       |132          |135         |
|Test06_PushReplication  |dz=1000, az=0, nd=1000           |1415      |839          |785         |
|Test07_PullReplication  |dz=1000, az=0, nd=1000           |829       |835          |707         |
|Test08_DocRevisions     |dz=100, nu=25                    |8554      |8853         |8985        |
|Test09_LoadDB           |dz=1000, nu=1000, nr=5           |89        |92           |91          |
|Test10_DeleteDB         |dz=1000, nd=1000                 |4         |4            |4           |
|Test11_DeleteDocs       |dz=1000, nd=1000                 |3417      |3610         |3720        |
|Test12_IndexView        |nd=1000                          |74        |80           |82          |
|Test13_QueryView        |nd=1000                          |13        |15           |13          |
|Test14_ReduceView       |nd=1000                          |10        |9            |10          |
|Test15_AllDocsQuery     |dz=1000, nd=1000                 |14        |14           |14          |
|Test16_CompactDB        |dz=1000, az=100000, na=1, nrev=25|697       |748          |751         |

###Note
- All tests ran on an iPhone 6 device, iOS 9.3.2