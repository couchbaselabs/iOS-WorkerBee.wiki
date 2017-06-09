SQLite

|Test                    |Parameters                       |1.2.1     |1.3.0-56     |1.3.1-5     |1.4-35      |1.4.0.1-3   |
|------------------------|---------------------------------|----------|-------------|------------|------------|------------|
|Test01_CreateDocs       |dz=1000, nd=1000                 |318       |262          |260         |176         |189
|Test02_CreateDocsNoTrans|dz=1000, nd=1000                 |1065      |1020         |1059        |962         |1102
|Test03_ReadDocs         |dz=1000, nd=1000                 |107       |97           |98          |100         |102
|Test04_CreateAttachments|az=500000, nd=100                |1318      |1236         |1280        |1299        |1305
|Test05_ReadAttachments  |az=500000, nd=100                |336       |306          |327         |326         |131*
|Test06_PushReplication  |dz=1000, az=0, nd=1000           |1077      |880          |835         |841         |997
|Test07_PullReplication  |dz=1000, az=0, nd=1000           |1288      |1214         |1051        |893         |842
|Test08_DocRevisions     |dz=100, nu=25                    |23232     |23923        |22576       |1936        |2208
|Test09_LoadDB           |dz=1000, nu=1000, nr=5           |99        |93           |95          |92          |188*
|Test10_DeleteDB         |dz=1000, nd=1000                 |59        |45           |46          |47          |153*
|Test11_DeleteDocs       |dz=1000, nd=1000                 |8908      |9007         |8810        |792         |1073
|Test12_IndexView        |nd=1000                          |55        |62           |62          |52          |62
|Test13_QueryView        |nd=1000                          |18        |17           |18          |20          |17
|Test14_ReduceView       |nd=1000                          |12        |11           |12          |11          |11
|Test15_AllDocsQuery     |dz=1000, nd=1000                 |13        |14           |14          |12          |12
|Test16_CompactDB        |dz=1000, az=100000, na=1, nrev=25|6621      |1919         |1596        |1525        |5501*

ForestDB

|Test                    |Parameters                       |1.2.1     |1.3.0-56     |1.3.1-5     |1.4-35      |1.4.0.1-3   |
|------------------------|---------------------------------|----------|-------------|------------|------------|------------|
|Test01_CreateDocs       |dz=1000, nd=1000                 |182       |196          |198         |180         |193
|Test02_CreateDocsNoTrans|dz=1000, nd=1000                 |3821      |3882         |3910        |3532        |4023
|Test03_ReadDocs         |dz=1000, nd=1000                 |58        |50           |47          |50          |49
|Test04_CreateAttachments|az=500000, nd=100                |1351      |1183         |1198        |1331        |1334
|Test05_ReadAttachments  |az=500000, nd=100                |228       |132          |135         |274         |250
|Test06_PushReplication  |dz=1000, az=0, nd=1000           |1415      |839          |785         |909         |1057
|Test07_PullReplication  |dz=1000, az=0, nd=1000           |829       |835          |707         |794         |857
|Test08_DocRevisions     |dz=100, nu=25                    |8554      |8853         |8985        |8720        |9402
|Test09_LoadDB           |dz=1000, nu=1000, nr=5           |89        |92           |91          |96          |83
|Test10_DeleteDB         |dz=1000, nd=1000                 |4         |4            |4           |3           |4
|Test11_DeleteDocs       |dz=1000, nd=1000                 |3417      |3610         |3720        |3368        |3532
|Test12_IndexView        |nd=1000                          |74        |80           |82          |84          |79
|Test13_QueryView        |nd=1000                          |13        |15           |13          |14          |12
|Test14_ReduceView       |nd=1000                          |10        |9            |10          |9           |9
|Test15_AllDocsQuery     |dz=1000, nd=1000                 |14        |14           |14          |15          |13
|Test16_CompactDB        |dz=1000, az=100000, na=1, nrev=25|697       |748          |751         |788         |601

### Note
- All tests ran on an iPhone 6 device, iOS 9.3.2
- 1.4-35 Tests ran on an iPhone 6 device, iOS 10.2 with SGW 1.4-55
- 1.4.1-3 Tests ran on an iPhone 6 device, iOS 10.3.2 with SGW 1.4.1