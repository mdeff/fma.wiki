# Known issues (errata)

Below are issues affecting the [`rc1` data release](https://github.com/mdeff/fma#history) that cannot be fixed without a data update. As updating is disruptive (it'll break code and make results non-comparable), it should be done sparingly, e.g., to fix a fatal flaw or many small ones discovered over time. See also [#41](https://github.com/mdeff/fma/issues/41).

## Excerpts shorter than 30s and erroneous audio length metadata

Issues: [#4](https://github.com/mdeff/fma/issues/4), [#8](https://github.com/mdeff/fma/issues/8), [#36](https://github.com/mdeff/fma/issues/36), [#44](https://github.com/mdeff/fma/issues/44), [#49](https://github.com/mdeff/fma/issues/49).

Due to erroneous length metadata, some tracks (in `fma_small.zip`, `fma_medium.zip`, and `fma_large.zip`) have less than 30s of audio. Libraries might crash when loading files with no audio at all (length 0s). Your best option is to ignore those files or catch library errors.

<details><summary>List of the 6 shorter tracks in <code>fma_small.zip</code>.</summary>

```
fma_small/098/098565.mp3 => 1.6s
fma_small/098/098567.mp3 => 0.5s
fma_small/098/098569.mp3 => 1.5s
fma_small/099/099134.mp3 => 0s
fma_small/108/108925.mp3 => 0s
fma_small/133/133297.mp3 => 0s
```

</details>

<details><summary>List of the 21 shorter tracks in <code>fma_medium.zip</code>.</summary>

```
fma_medium/001/001486.mp3 => 0s
fma_medium/005/005574.mp3 => 0s
fma_medium/065/065753.mp3 => 0s
fma_medium/080/080391.mp3 => 0s
fma_medium/098/098558.mp3 => 0s
fma_medium/098/098559.mp3 => 0s
fma_medium/098/098560.mp3 => 0s
fma_medium/098/098565.mp3 => 1.6s
fma_medium/098/098566.mp3 => 6.2s
fma_medium/098/098567.mp3 => 0.5s
fma_medium/098/098568.mp3 => 6.6s
fma_medium/098/098569.mp3 => 1.5s
fma_medium/098/098571.mp3 => 0s
fma_medium/099/099134.mp3 => 0s
fma_medium/105/105247.mp3 => 0s
fma_medium/108/108924.mp3 => 27.4s
fma_medium/108/108925.mp3 => 0s
fma_medium/126/126981.mp3 => 0s
fma_medium/127/127336.mp3 => 0s
fma_medium/133/133297.mp3 => 0s
fma_medium/143/143992.mp3 => 0s
```

</details>

<details><summary>Partial list of 162 shorter tracks in <code>fma_large.zip</code>.</summary>

```
fma_large/001/001486.mp3
fma_large/002/002624.mp3
fma_large/003/003284.mp3
fma_large/005/005574.mp3
fma_large/008/008669.mp3
fma_large/010/010116.mp3
fma_large/011/011583.mp3
fma_large/012/012838.mp3
fma_large/013/013529.mp3
fma_large/014/014116.mp3
fma_large/014/014180.mp3
fma_large/020/020814.mp3
fma_large/022/022554.mp3
fma_large/023/023429.mp3
fma_large/023/023430.mp3
fma_large/023/023431.mp3
fma_large/025/025173.mp3
fma_large/025/025174.mp3
fma_large/025/025175.mp3
fma_large/025/025176.mp3
fma_large/025/025180.mp3
fma_large/029/029345.mp3
fma_large/029/029346.mp3
fma_large/029/029352.mp3
fma_large/029/029356.mp3
fma_large/033/033411.mp3
fma_large/033/033413.mp3
fma_large/033/033414.mp3
fma_large/033/033417.mp3
fma_large/033/033418.mp3
fma_large/033/033419.mp3
fma_large/033/033425.mp3
fma_large/035/035725.mp3
fma_large/039/039363.mp3
fma_large/041/041745.mp3
fma_large/042/042986.mp3
fma_large/043/043753.mp3
fma_large/050/050594.mp3
fma_large/050/050782.mp3
fma_large/053/053668.mp3
fma_large/054/054569.mp3
fma_large/054/054582.mp3
fma_large/061/061480.mp3
fma_large/061/061822.mp3
fma_large/063/063422.mp3
fma_large/063/063997.mp3
fma_large/065/065753.mp3
fma_large/072/072656.mp3
fma_large/072/072980.mp3
fma_large/073/073510.mp3
fma_large/080/080391.mp3
fma_large/080/080553.mp3
fma_large/082/082699.mp3
fma_large/084/084503.mp3
fma_large/084/084504.mp3
fma_large/084/084522.mp3
fma_large/084/084524.mp3
fma_large/086/086656.mp3
fma_large/086/086659.mp3
fma_large/086/086661.mp3
fma_large/086/086664.mp3
fma_large/087/087057.mp3
fma_large/090/090244.mp3
fma_large/090/090245.mp3
fma_large/090/090247.mp3
fma_large/090/090248.mp3
fma_large/090/090250.mp3
fma_large/090/090252.mp3
fma_large/090/090253.mp3
fma_large/090/090442.mp3
fma_large/090/090445.mp3
fma_large/091/091206.mp3
fma_large/092/092479.mp3
fma_large/094/094052.mp3
fma_large/094/094234.mp3
fma_large/095/095253.mp3
fma_large/096/096203.mp3
fma_large/096/096207.mp3
fma_large/096/096210.mp3
fma_large/098/098105.mp3
fma_large/098/098558.mp3
fma_large/098/098559.mp3
fma_large/098/098560.mp3
fma_large/098/098562.mp3
fma_large/098/098571.mp3
fma_large/099/099134.mp3
fma_large/101/101265.mp3
fma_large/101/101272.mp3
fma_large/101/101275.mp3
fma_large/102/102241.mp3
fma_large/102/102243.mp3
fma_large/102/102247.mp3
fma_large/102/102249.mp3
fma_large/102/102289.mp3
fma_large/105/105247.mp3
fma_large/106/106409.mp3
fma_large/106/106412.mp3
fma_large/106/106415.mp3
fma_large/106/106628.mp3
fma_large/108/108920.mp3
fma_large/108/108925.mp3
fma_large/109/109266.mp3
fma_large/110/110236.mp3
fma_large/115/115610.mp3
fma_large/117/117441.mp3
fma_large/126/126981.mp3
fma_large/127/127336.mp3
fma_large/127/127928.mp3
fma_large/129/129207.mp3
fma_large/129/129800.mp3
fma_large/130/130328.mp3
fma_large/130/130748.mp3
fma_large/130/130751.mp3
fma_large/131/131545.mp3
fma_large/133/133297.mp3
fma_large/133/133641.mp3
fma_large/133/133647.mp3
fma_large/134/134887.mp3
fma_large/140/140449.mp3
fma_large/140/140450.mp3
fma_large/140/140451.mp3
fma_large/140/140452.mp3
fma_large/140/140453.mp3
fma_large/140/140454.mp3
fma_large/140/140455.mp3
fma_large/140/140456.mp3
fma_large/140/140457.mp3
fma_large/140/140458.mp3
fma_large/140/140459.mp3
fma_large/140/140460.mp3
fma_large/140/140461.mp3
fma_large/140/140462.mp3
fma_large/140/140463.mp3
fma_large/140/140464.mp3
fma_large/140/140465.mp3
fma_large/140/140466.mp3
fma_large/140/140467.mp3
fma_large/140/140468.mp3
fma_large/140/140469.mp3
fma_large/140/140470.mp3
fma_large/140/140471.mp3
fma_large/140/140472.mp3
fma_large/142/142614.mp3
fma_large/143/143992.mp3
fma_large/144/144518.mp3
fma_large/144/144619.mp3
fma_large/145/145056.mp3
fma_large/146/146056.mp3
fma_large/147/147419.mp3
fma_large/147/147424.mp3
fma_large/148/148786.mp3
fma_large/148/148787.mp3
fma_large/148/148788.mp3
fma_large/148/148789.mp3
fma_large/148/148790.mp3
fma_large/148/148791.mp3
fma_large/148/148792.mp3
fma_large/148/148793.mp3
fma_large/148/148794.mp3
fma_large/148/148795.mp3
fma_large/151/151920.mp3
fma_large/155/155051.mp3
```

</details>

## Erroneous ID3 tags

Issue: [#27](https://github.com/mdeff/fma/issues/27).

Erroneous ID3 tags in some tracks might induce some software to wrongly believe that those tracks were encoded at an exceedingly large bitrate (>100M). An option is to remove all ID3 tags.

<details><summary>List of 251 tracks with presumably bad ID3 tags in <code>fma_full.zip</code>.</summary>

```
fma_full/023/023430.mp3 => 4.16Mpbs
fma_full/024/024080.mp3 => 1.60Mpbs
fma_full/027/027831.mp3 => 1.23Mpbs
fma_full/027/027834.mp3 => 1.40Mpbs
fma_full/028/028912.mp3 => 1.01Mpbs
fma_full/034/034784.mp3 => 1.76Mpbs
fma_full/040/040691.mp3 => 1.18Mpbs
fma_full/040/040728.mp3 => 1.06Mpbs
fma_full/042/042284.mp3 => 1.87Mpbs
fma_full/044/044975.mp3 => 1.20Mpbs
fma_full/044/044978.mp3 => 1.63Mpbs
fma_full/047/047814.mp3 => 3.34Mpbs
fma_full/047/047816.mp3 => 1.45Mpbs
fma_full/047/047817.mp3 => 1.11Mpbs
fma_full/047/047818.mp3 => 1.25Mpbs
fma_full/047/047819.mp3 => 1.70Mpbs
fma_full/049/049463.mp3 => 1.30Mpbs
fma_full/051/051114.mp3 => 1.53Mpbs
fma_full/051/051115.mp3 => 1.04Mpbs
fma_full/051/051334.mp3 => 8.22Mpbs
fma_full/051/051335.mp3 => 1.43Mpbs
fma_full/051/051354.mp3 => 1.18Mpbs
fma_full/052/052182.mp3 => 1.28Mpbs
fma_full/052/052463.mp3 => 1.77Mpbs
fma_full/052/052464.mp3 => 1.34Mpbs
fma_full/061/061801.mp3 => 3.49Mpbs
fma_full/061/061803.mp3 => 1.11Mpbs
fma_full/061/061805.mp3 => 6.82Mpbs
fma_full/061/061810.mp3 => 1.72Mpbs
fma_full/062/062632.mp3 => 2.16Mpbs
fma_full/062/062635.mp3 => 1.19Mpbs
fma_full/063/063160.mp3 => 1.09Mpbs
fma_full/063/063167.mp3 => 1.07Mpbs
fma_full/069/069045.mp3 => 1.23Mpbs
fma_full/071/071726.mp3 => 1.15Mpbs
fma_full/071/071826.mp3 => 153Mpbs
fma_full/071/071827.mp3 => 160Mpbs
fma_full/072/072652.mp3 => 1.10Mpbs
fma_full/077/077724.mp3 => 1.12Mpbs
fma_full/080/080890.mp3 => 1.29Mpbs
fma_full/080/080930.mp3 => 1.09Mpbs
fma_full/080/080945.mp3 => 1.33Mpbs
fma_full/080/080974.mp3 => 1.16Mpbs
fma_full/080/080977.mp3 => 1.48Mpbs
fma_full/080/080985.mp3 => 1.35Mpbs
fma_full/080/080991.mp3 => 1.06Mpbs
fma_full/081/081000.mp3 => 1.03Mpbs
fma_full/081/081010.mp3 => 1.55Mpbs
fma_full/084/084404.mp3 => 1.29Mpbs
fma_full/087/087178.mp3 => 1.02Mpbs
fma_full/087/087435.mp3 => 164Mpbs
fma_full/087/087744.mp3 => 141Mpbs
fma_full/088/088047.mp3 => 3.43Mpbs
fma_full/088/088090.mp3 => 3.42Mpbs
fma_full/091/091307.mp3 => 3.67Mpbs
fma_full/091/091313.mp3 => 1.47Mpbs
fma_full/094/094672.mp3 => 1.27Mpbs
fma_full/094/094784.mp3 => 186Mpbs
fma_full/095/095252.mp3 => 193Mpbs
fma_full/095/095253.mp3 => 187Mpbs
fma_full/095/095256.mp3 => 138Mpbs
fma_full/095/095257.mp3 => 224Mpbs
fma_full/095/095258.mp3 => 127Mpbs
fma_full/095/095259.mp3 => 227Mpbs
fma_full/095/095260.mp3 => 195Mpbs
fma_full/095/095261.mp3 => 167Mpbs
fma_full/095/095262.mp3 => 174Mpbs
fma_full/095/095263.mp3 => 178Mpbs
fma_full/095/095264.mp3 => 146Mpbs
fma_full/095/095266.mp3 => 189Mpbs
fma_full/095/095267.mp3 => 163Mpbs
fma_full/095/095268.mp3 => 162Mpbs
fma_full/095/095269.mp3 => 192Mpbs
fma_full/095/095270.mp3 => 203Mpbs
fma_full/095/095287.mp3 => 159Mpbs
fma_full/095/095288.mp3 => 146Mpbs
fma_full/095/095289.mp3 => 192Mpbs
fma_full/095/095293.mp3 => 211Mpbs
fma_full/095/095294.mp3 => 193Mpbs
fma_full/095/095296.mp3 => 191Mpbs
fma_full/095/095297.mp3 => 187Mpbs
fma_full/095/095298.mp3 => 189Mpbs
fma_full/097/097127.mp3 => 116Mpbs
fma_full/098/098446.mp3 => 170Mpbs
fma_full/098/098451.mp3 => 192Mpbs
fma_full/099/099673.mp3 => 3.17Mpbs
fma_full/102/102139.mp3 => 182Mpbs
fma_full/102/102144.mp3 => 187Mpbs
fma_full/106/106585.mp3 => 189Mpbs
fma_full/106/106586.mp3 => 199Mpbs
fma_full/106/106587.mp3 => 180Mpbs
fma_full/106/106588.mp3 => 199Mpbs
fma_full/106/106589.mp3 => 197Mpbs
fma_full/108/108855.mp3 => 156Mpbs
fma_full/109/109319.mp3 => 1.67Mpbs
fma_full/109/109321.mp3 => 1.00Mpbs
fma_full/111/111298.mp3 => 1.14Mpbs
fma_full/113/113016.mp3 => 174Mpbs
fma_full/113/113017.mp3 => 188Mpbs
fma_full/113/113018.mp3 => 194Mpbs
fma_full/113/113019.mp3 => 193Mpbs
fma_full/113/113020.mp3 => 195Mpbs
fma_full/113/113021.mp3 => 194Mpbs
fma_full/113/113022.mp3 => 191Mpbs
fma_full/113/113023.mp3 => 206Mpbs
fma_full/113/113024.mp3 => 186Mpbs
fma_full/113/113025.mp3 => 189Mpbs
fma_full/113/113026.mp3 => 187Mpbs
fma_full/113/113027.mp3 => 196Mpbs
fma_full/113/113028.mp3 => 194Mpbs
fma_full/113/113828.mp3 => 2.23Mpbs
fma_full/113/113829.mp3 => 1.19Mpbs
fma_full/113/113830.mp3 => 1.34Mpbs
fma_full/113/113831.mp3 => 1.63Mpbs
fma_full/113/113833.mp3 => 3.24Mpbs
fma_full/113/113834.mp3 => 1.82Mpbs
fma_full/113/113836.mp3 => 1.87Mpbs
fma_full/113/113837.mp3 => 1.14Mpbs
fma_full/113/113838.mp3 => 2.01Mpbs
fma_full/113/113839.mp3 => 3.72Mpbs
fma_full/113/113840.mp3 => 1.46Mpbs
fma_full/113/113841.mp3 => 2.06Mpbs
fma_full/113/113844.mp3 => 2.12Mpbs
fma_full/113/113845.mp3 => 3.93Mpbs
fma_full/113/113847.mp3 => 1.23Mpbs
fma_full/113/113849.mp3 => 1.24Mpbs
fma_full/113/113851.mp3 => 1.25Mpbs
fma_full/113/113852.mp3 => 2.16Mpbs
fma_full/113/113853.mp3 => 2.17Mpbs
fma_full/113/113854.mp3 => 2.17Mpbs
fma_full/113/113855.mp3 => 2.21Mpbs
fma_full/113/113856.mp3 => 2.17Mpbs
fma_full/113/113857.mp3 => 3.98Mpbs
fma_full/113/113858.mp3 => 2.16Mpbs
fma_full/113/113859.mp3 => 2.17Mpbs
fma_full/113/113862.mp3 => 2.16Mpbs
fma_full/113/113863.mp3 => 2.17Mpbs
fma_full/113/113864.mp3 => 4.01Mpbs
fma_full/113/113865.mp3 => 4.01Mpbs
fma_full/113/113866.mp3 => 4.01Mpbs
fma_full/113/113867.mp3 => 2.17Mpbs
fma_full/113/113868.mp3 => 1.25Mpbs
fma_full/113/113869.mp3 => 2.17Mpbs
fma_full/113/113870.mp3 => 4.01Mpbs
fma_full/113/113871.mp3 => 2.17Mpbs
fma_full/113/113872.mp3 => 1.25Mpbs
fma_full/113/113873.mp3 => 2.17Mpbs
fma_full/113/113874.mp3 => 4.01Mpbs
fma_full/113/113877.mp3 => 1.25Mpbs
fma_full/113/113878.mp3 => 4.01Mpbs
fma_full/113/113879.mp3 => 2.17Mpbs
fma_full/113/113880.mp3 => 1.25Mpbs
fma_full/113/113881.mp3 => 4.01Mpbs
fma_full/113/113882.mp3 => 1.81Mpbs
fma_full/113/113884.mp3 => 2.17Mpbs
fma_full/113/113885.mp3 => 1.56Mpbs
fma_full/113/113886.mp3 => 4.01Mpbs
fma_full/113/113887.mp3 => 1.00Mpbs
fma_full/113/113888.mp3 => 2.19Mpbs
fma_full/113/113889.mp3 => 1.57Mpbs
fma_full/113/113890.mp3 => 2.21Mpbs
fma_full/113/113891.mp3 => 4.06Mpbs
fma_full/113/113892.mp3 => 1.27Mpbs
fma_full/113/113893.mp3 => 2.21Mpbs
fma_full/113/113894.mp3 => 2.21Mpbs
fma_full/113/113895.mp3 => 4.06Mpbs
fma_full/113/113896.mp3 => 1.58Mpbs
fma_full/113/113898.mp3 => 1.27Mpbs
fma_full/113/113899.mp3 => 2.21Mpbs
fma_full/113/113900.mp3 => 1.27Mpbs
fma_full/113/113901.mp3 => 2.21Mpbs
fma_full/113/113902.mp3 => 2.23Mpbs
fma_full/113/113903.mp3 => 1.60Mpbs
fma_full/113/113904.mp3 => 1.28Mpbs
fma_full/113/113906.mp3 => 4.14Mpbs
fma_full/113/113907.mp3 => 1.61Mpbs
fma_full/113/113908.mp3 => 2.91Mpbs
fma_full/113/113909.mp3 => 2.91Mpbs
fma_full/113/113910.mp3 => 4.19Mpbs
fma_full/113/113911.mp3 => 1.33Mpbs
fma_full/113/113912.mp3 => 2.35Mpbs
fma_full/113/113913.mp3 => 2.35Mpbs
fma_full/113/113914.mp3 => 1.34Mpbs
fma_full/113/113915.mp3 => 1.34Mpbs
fma_full/113/113916.mp3 => 1.00Mpbs
fma_full/113/113917.mp3 => 2.35Mpbs
fma_full/113/113918.mp3 => 2.35Mpbs
fma_full/113/113919.mp3 => 4.33Mpbs
fma_full/113/113921.mp3 => 2.42Mpbs
fma_full/113/113922.mp3 => 2.42Mpbs
fma_full/113/113923.mp3 => 2.42Mpbs
fma_full/113/113926.mp3 => 1.36Mpbs
fma_full/113/113928.mp3 => 2.69Mpbs
fma_full/114/114497.mp3 => 1.47Mpbs
fma_full/115/115249.mp3 => 1.20Mpbs
fma_full/115/115824.mp3 => 1.13Mpbs
fma_full/115/115825.mp3 => 1.34Mpbs
fma_full/115/115826.mp3 => 1.03Mpbs
fma_full/117/117653.mp3 => 1.08Mpbs
fma_full/117/117654.mp3 => 1.15Mpbs
fma_full/119/119995.mp3 => 1.52Mpbs
fma_full/120/120491.mp3 => 1.10Mpbs
fma_full/122/122130.mp3 => 1.05Mpbs
fma_full/122/122887.mp3 => 1.15Mpbs
fma_full/122/122888.mp3 => 2.92Mpbs
fma_full/122/122893.mp3 => 1.22Mpbs
fma_full/122/122900.mp3 => 2.27Mpbs
fma_full/126/126316.mp3 => 180Mpbs
fma_full/126/126317.mp3 => 186Mpbs
fma_full/126/126318.mp3 => 194Mpbs
fma_full/126/126319.mp3 => 201Mpbs
fma_full/126/126320.mp3 => 192Mpbs
fma_full/126/126321.mp3 => 180Mpbs
fma_full/127/127336.mp3 => 1.15Mpbs
fma_full/128/128226.mp3 => 1.32Mpbs
fma_full/128/128538.mp3 => 184Mpbs
fma_full/129/129836.mp3 => 197Mpbs
fma_full/129/129840.mp3 => 227Mpbs
fma_full/130/130972.mp3 => 1.05Mpbs
fma_full/131/131340.mp3 => 2.33Mpbs
fma_full/131/131812.mp3 => 235Mpbs
fma_full/131/131813.mp3 => 196Mpbs
fma_full/131/131814.mp3 => 245Mpbs
fma_full/131/131817.mp3 => 209Mpbs
fma_full/133/133735.mp3 => 265Mpbs
fma_full/136/136868.mp3 => 247Mpbs
fma_full/136/136869.mp3 => 228Mpbs
fma_full/136/136870.mp3 => 247Mpbs
fma_full/136/136871.mp3 => 213Mpbs
fma_full/136/136874.mp3 => 217Mpbs
fma_full/136/136876.mp3 => 188Mpbs
fma_full/138/138484.mp3 => 203Mpbs
fma_full/138/138485.mp3 => 141Mpbs
fma_full/138/138488.mp3 => 220Mpbs
fma_full/139/139671.mp3 => 220Mpbs
fma_full/139/139674.mp3 => 312Mpbs
fma_full/140/140082.mp3 => 1.10Mpbs
fma_full/140/140087.mp3 => 3.52Mpbs
fma_full/140/140098.mp3 => 1.20Mpbs
fma_full/140/140789.mp3 => 196Mpbs
fma_full/140/140790.mp3 => 191Mpbs
fma_full/140/140791.mp3 => 156Mpbs
fma_full/140/140794.mp3 => 189Mpbs
fma_full/140/140853.mp3 => 185Mpbs
fma_full/140/140854.mp3 => 215Mpbs
fma_full/146/146596.mp3 => 1.38Mpbs
fma_full/146/146597.mp3 => 1.19Mpbs
fma_full/146/146598.mp3 => 1.03Mpbs
fma_full/147/147903.mp3 => 1.50Mpbs
fma_full/152/152974.mp3 => 2.38Mpbs
fma_full/152/152976.mp3 => 2.32Mpbs
```

</details>

## Duplicate tracks

Issue: [#23](https://github.com/mdeff/fma/issues/23).

There are 937 tracks (out of 106,574 in `fma_full.zip`) that have at least one exact duplicate.