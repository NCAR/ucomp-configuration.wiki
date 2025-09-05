Cookbooks that were used during commissioning.

Notes: 
- Data are reported in two tables: the first, L1, contains the data that passed quality checks, and the second, L0, contains the raw files ingested in the pipeline.
- At some point, we swapped from ckb to cbk, so many of the recipes repeat
- Early in the mission, we did our lyot filter wavelength calibration **scans** on flats to find the peak transmission in the prefilter.  However, in September 2021, we switched to examining science data to identify the peak of the emission line, at 691.  This is why 691_Scan_coronal shows up in the L1 but not 1079_Scan

L1 ucomp_files table  
min(date_obs) | max(date_obs) | obs_plan | min(ntunes) | max(ntunes) | count(*) | Description
-- | -- | -- | -- | -- | -- | --
Waves |  |  |  |  | |
2021-09-23 20:47:58 | 2025-03-24 21:03:55 | waves_1074_1hour.cbk | 3 | 3 | 76188  | 1 hour waves program
2021-08-26 21:57:36 | 2021-09-22 19:30:35 | waves_1074_1hour.ckb | 3 | 3 | 5847  | 1 hour waves program
Synoptic no flats |  |  |  | | |
2022-04-13 17:41:11 | 2022-11-26 0:49:43 | all_wavelength_coronal.cbk | 3 | 13 | 27515 | Synoptics program
2021-09-23 18:55:33 | 2022-04-12 20:07:26 | all_wavelenght_coronal.cbk | 3 | 13 | 23002 | Synoptics program
2021-07-15 17:31:43 | 2021-09-22 18:18:41 | all_coronal_7.ckb | 7 | 7 | 8368 | Synoptics program with 7 tunings
Synoptic with flats |  |  |  | | |
2022-05-17 18:17:33 | 2022-08-16 19:49:27 | poor-weather-coronal-with-flats.cbk | 3 | 3 | 159 | Synoptics program with mixed flats
2024-04-09 19:05:37 | 2024-04-09 19:24:57 | feXIII_cross_calibration.cbk | 7 | 8 | 12 | | Eclipse cross calibration
2025-03-22 22:13:07 | 2025-03-24 20:15:46 | synoptic-original-lines.cbk | 5 | 5 | 41 | Synoptics program with mixed flats
2024-04-09 18:00:09 | 2024-04-09 21:46:58 | synoptic-old.cbk | 5 | 5 | 35 | Synoptics program with mixed flats
Lyot filter tuning scans on the corona  |  |  |  | | |
2022-11-19 17:58:32 | 2022-11-24 17:53:51 | new_wave_scan.cbk | 5 | 21 | 78 | Tuning scans to find 2022 new filters
2021-09-17 20:25:09 | 2021-09-19 17:54:56 | 691_Scan_coronal.ckb | 21 | 21 | 12 | Tuning scans to find any 691
2024-03-30 20:41:28 | 2024-03-30 21:11:33 | oldLineFineScan.cbk | 7 | 9 | 5 | Tuning scans to find lava flow drift
Engeneering tests  |  |  |  | | |
2021-09-03 19:01:33 | 2021-09-22 19:05:25 | sumtest-1074.ckb | 3 | 3 | 247 | Test to verify that co-adding worked as expected (this is probably good science data)
2021-09-24 21:05:17 | 2021-09-29 21:00:48 | sumtest-1074.cbk | 3 | 3 | 84 | Test to verify that co-adding worked as expected (this is probably good science data)





L0 ucomp_raw table  
min(date_obs) | max(date_obs) | obs_plan | count(*) | Description
-- | -- | -- | -- | --
Waves |  |  |  | 
2021-09-23 20:47:02 | 2025-03-24 21:03:55 | waves_1074_1hour.cbk | 29822 | 1 hour waves program
2021-08-25 4:54:28 | 2021-08-25 5:10:53 | waves_1074_2_2beams_16sums_120_repeats.ckb | 22  | 1 hour waves program
2021-08-26 21:56:21 | 2021-09-22 19:31:05 | waves_1074_1hour.ckb | 2027 | 1 hour waves program
Synoptic no flats |  |  |  |
2022-04-13 17:39:29 | 2022-11-26 0:52:17 | all_wavelength_coronal.cbk | 11070 | Synopitc program
2021-09-22 20:10:21 | 2022-04-12 20:07:26 | all_wavelenght_coronal.cbk | 9788 | Synopitc program 
2021-07-15 17:30:35 | 2021-09-22 18:18:41 | all_coronal_7.ckb | 5014  | 7-point wide scan Synoptic program
2024-04-09 17:49:43 | 2024-04-09 21:46:58 | synoptic-old.cbk | 23 | Synopitc program (eclipse/parker)
Synoptic and flats |  |  |  |
2022-04-03 0:58:43 | 2022-08-16 19:49:27 | poor-weather-coronal-with-flats.cbk | 125 | Synopitc program  with mixed flats
2024-04-09 18:50:48 | 2024-04-09 19:24:57 | feXIII_cross_calibration.cbk | 7  | Synoptic program (eclipse/parker)
2025-03-22 21:08:22 | 2025-03-24 20:20:00 | synoptic-original-lines.cbk | 67  | Synopitc program
Synoptic flats |  |  |  |
2022-04-13 17:24:11 | 2022-11-25 23:15:22 | all_wavelength_coronal_flat.cbk | 3168 | Flats for synopitc program
2021-09-22 19:31:57 | 2022-04-13 17:18:25 | all_wavelenght_coronal_flat.cbk | 2497 | Flats for synopitc program
2021-07-15 17:11:24 | 2021-09-22 17:30:18 | all_coronal_7_flats.ckb | 1938 | 7 point wide scan Synopitc program
2024-04-09 18:32:04 | 2024-04-09 18:49:44 | synoptic-old-flat.cbk | 5  | Flats for the Synoptic program
flats engenering |  |  |  |
2021-09-25 0:04:27 | 2021-09-25 0:40:23 | all_coronal_7_flats-withocculter.cbk | 19 | Flats for Synopitc program occulter in beam
2021-09-20 21:22:43 | 2021-09-20 21:58:19 | all_coronal_7_flats-withocculter.ckb | 19 | Flats for Synopitc program occulter in beam
2021-12-17 19:28:22 | 2022-07-22 20:51:07 | no-occulter-flat.cbk | 363 | Flat testing with and with out the occulter
dark engineering |  |  |  | 
2021-09-23 17:28:48 | 2022-11-09 22:25:15 | dark_80ms_2beam_16sums_BOTH.cbk | 328 | Dark testing
2021-12-04 19:15:46 | 2022-11-06 18:01:52 | dark.cbk | 196 | Dark testing
2021-09-23 21:49:03 | 2022-02-13 0:38:35 | dark_200_1sums_80ms.cbk | 163 | Dark testing
2021-07-30 18:49:57 | 2021-09-22 22:31:23 | dark_200_200_1sums_80ms.ckb | 144 | Dark testing
2021-07-15 19:16:37 | 2021-07-27 18:23:22 | 80ms_dark.ckb | 9 | Dark test
2021-07-30 16:41:50 | 2021-09-22 22:20:04 | dark_80ms_2beam_16sums_BOTH.ckb | 110
Lyot tuning flat signal search |  |  |  |
2021-07-15 18:08:02 | 2021-09-22 16:41:35 | 530_Scan.ckb | 77 |  Filter drift scan 530
2021-09-23 17:30:49 | 2022-02-17 17:52:08 | 530_Scan.cbk | 12 | Filter drift scan 530
2021-07-15 18:23:22 | 2021-09-22 16:44:34 | 637_Scan.ckb | 73 |  Filter drift scan 637
2021-09-23 17:33:48 | 2022-02-17 17:53:57 | 637_Scan.cbk | 109 | Filter drift scan 637
2021-07-15 18:38:22 | 2021-09-22 16:47:31 | 656_Scan.ckb | 68 |  Filter drift scan 656
2021-09-23 17:36:45 | 2022-02-09 17:40:30 | 656_Scan.cbk | 100 |  Filter drift scan 656
2021-07-15 18:53:22 | 2021-09-22 16:50:28 | 691_Scan.ckb | 62 |  Filter drift scan 691
2021-09-23 17:39:42 | 2022-02-17 17:55:47 | 691_Scan.cbk | 12 | Filter drift scan 691
2021-07-15 18:57:58 | 2021-09-22 16:53:25 | 706_Scan.ckb | 60 |  Filter drift scan 706
2021-09-23 17:59:53 | 2022-02-17 17:57:36 | 706_Scan.cbk | 11 | Filter drift scan 706
2021-07-15 19:02:36 | 2021-09-22 16:56:23 | 789_Scan.ckb | 60 |  Filter drift scan 789
2021-09-23 18:05:04 | 2022-02-17 17:59:25 | 789_Scan.cbk | 105 |  Filter drift scan 789
2021-07-15 19:07:14 | 2021-09-22 16:59:23 | 1074_Scan.ckb | 58 |  Filter drift scan 1074
2021-09-23 18:08:03 | 2024-03-30 20:18:42 | 1074_Scan.cbk | 115 | Filter drift scan (mostly 1074)
2021-07-15 19:10:29 | 2021-09-22 17:02:19 | 1079_Scan.ckb | 57 |  Filter drift scan 1079
2021-09-23 18:11:00 | 2022-02-17 18:05:11 | 1079_Scan.cbk | 105 |  Filter drift scan 1079
2021-07-15 19:13:45 | 2021-09-22 17:05:16 | 1083_Scan.ckb | 57 |  Filter drift scan 1083
2021-09-23 18:13:57 | 2021-10-20 17:26:43 | 1083_Scan.cbk | 21 | Filter drift scan 1083
Lyot tuning coronal/flat signal search |  |  |  |
2021-09-23 18:08:03 | 2024-03-30 20:18:42 | 1074_Scan.cbk | 115 | 2021/2022 flat filter scan, 2024 flat and corona
Lyot tuning coronal signal search |  |  |  |
2021-09-15 20:25:47 | 2021-09-19 17:54:56 | 691_Scan_coronal.ckb | 8 | Filter drift scan 691
2021-09-15 20:28:44 | 2021-09-15 20:34:38 | 706_Scan_coronal.ckb | 2 | Filter drift scan 702
2022-11-18 18:11:10 | 2022-11-24 17:53:51 | new_wave_scan.cbk | 84 |  Filter drift scan new filters
2024-03-30 19:52:43 | 2024-03-30 21:52:32 | oldLineFineScan.cbk | 13 | Filter drift scan (lava flow checks)
2024-03-30 21:53:36 | 2024-03-30 21:56:54 | newLineFineScan.cbk | 2 | Filter drift scan (lava flow checks)
Polarzation calibration  |  |  |  |
2021-07-15 19:17:22 | 2021-09-22 18:22:05 | 530_Pol_Calibrate.ckb | 59  | Polarization calibration for 530
2021-09-23 20:06:37 | 2022-02-14 22:11:08 | 530_Pol_Calibrate.cbk | 11 | Polarization calibration for 530
2021-07-15 19:21:59 | 2021-09-22 18:26:27 | 637_Pol_Calibrate.ckb | 61  | Polarization calibration for 637
2021-09-23 20:10:59 | 2022-11-19 19:05:44 | 637_Pol_Calibrate.cbk | 179 | Polarization calibration for 637
2021-07-15 19:26:34 | 2021-09-22 18:30:46 | 656_Pol_Calibrate.ckb | 58  | Polarization calibration for 656
2021-09-23 20:15:18 | 2022-02-09 19:31:25 | 656_Pol_Calibrate.cbk | 86 |  Polarization calibration for 656
2022-11-18 19:46:40 | 2022-11-19 19:09:46 | 670_Pol_Calibrate.cbk | 2 | Polarization calibration for 670
2021-07-15 19:31:09 | 2021-09-22 18:35:06 | 691_Pol_Calibrate.ckb | 57 | Polarization calibration for 691
2021-09-23 20:19:38 | 2022-02-14 22:19:16 | 691_Pol_Calibrate.cbk | 11 | Polarization calibration for 691
2021-07-15 19:35:44 | 2021-09-22 18:39:35 | 706_Pol_Calibrate.ckb | 57 | Polarization calibration for 706
2021-09-23 20:23:57 | 2022-11-19 19:13:51 | 706_Pol_Calibrate.cbk | 96 |  Polarization calibration for 706
2022-11-18 19:54:57 | 2022-11-19 19:18:04 | 761_Pol_Calibrate.cbk | 2 | Polarization calibration for 761
2021-07-15 19:40:21 | 2021-09-22 18:43:55 | 789_Pol_Calibrate.ckb | 55 | Polarization calibration for 789
2021-09-23 20:28:27 | 2022-11-19 19:24:02 | 789_Pol_Calibrate.cbk | 176 | Polarization calibration for 789
2022-11-18 20:04:59 | 2022-11-19 19:28:06 | 802_Pol_Calibrate.cbk | 2 | Polarization calibration for 802
2022-11-18 20:09:03 | 2022-11-19 19:32:11 | 991_Pol_Calibrate.cbk | 2 | Polarization calibration for 991
2021-07-15 19:44:58 | 2021-09-22 22:22:45 | 1074_Pol_Calibrate.ckb | 103 | Polarization calibration for 1074
2021-09-23 20:32:49 | 2022-11-19 19:36:25 | 1074_Pol_Calibrate.cbk | 203 | Polarization calibration for 1074
2021-07-15 19:49:33 | 2021-09-22 18:52:36 | 1079_Pol_Calibrate.ckb | 54 | Polarization calibration for 1079
2021-09-23 20:37:08 | 2022-11-19 19:40:28 | 1079_Pol_Calibrate.cbk | 171 | Polarization calibration for 1079
2021-09-23 20:41:37 | 2021-10-20 19:43:09 | 1083_Pol_Calibrate.cbk | 17 |  Polarization calibration for 1083
2021-07-15 19:54:08 | 2021-09-22 18:56:57 | 1083_Pol_Calibrate.ckb | 53 | Polarization calibration for 1083
2024-04-09 20:43:10 | 2024-04-09 20:57:29 | Pol_Cal_Bright_Filters.cbk | 5 | Polarization calibration for bright lines
2024-03-30 22:20:17 | 2024-03-30 22:24:34 | Pol_Cal_All_Filters.cbk | 2 | Polarization calibration for all filters
Optical checks |  |  |  |
2021-11-04 19:31:29 | 2021-11-04 20:37:45 | diffuser-calibration.cbk | 43 | Diffuser calibration
2022-03-05 18:58:34 | 2022-11-15 20:07:50 | distortion.cbk | 43 | Distortion gird test
2022-03-05 19:26:59 | 2022-03-05 19:49:49 | measure-occulter.cbk | 33 | Occulter in set of flats to check occutler size
2022-11-12 19:21:19 | 2022-11-14 0:44:26 | spectragraph_validation.cbk | 23 | Wavelength tuning check on spectrgraph
2021-10-21 23:37:34 | 2022-11-15 2:26:06 | find_focus.cbk | 288 | O1 focus scan to check instrument focus
Other engeering |  |  |  |
2025-03-20 19:27:11 | 2025-03-20 21:06:34 | checkout.cbk | 34 | Pre-Parker engieering test to run all stages
2021-09-02 22:34:29 | 2021-09-02 22:44:02 | testsave.cbk | 8 | Software engnering test 
2021-09-24 21:03:33 | 2021-09-29 21:00:48 | sumtest-1074.cbk | 40 |  Engeering tests to verify numsum coadding
2021-09-03 19:00:19 | 2021-09-22 19:05:25 | sumtest-1074.ckb | 108 |  Engeering tests to verify numsum coadding


