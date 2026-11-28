# CRCSV · Fault localization in electronic-nose arrays

Can the other sensors in an array identify which sensor has drifted? CRCSV estimates each sensor’s healthy response from 11 peers of the same type. The evaluation uses 210 acquisitions from the 96-sensor DS-PS array and injects five fault families at three severity levels.

| Test condition | Array detection AUROC | Balanced sensor localization AP |
| --- | ---: | ---: |
| Low-severity sensor loss | 1.0000 | 0.9947 |
| Low-severity gain change | 0.9766 | 0.8648 |
| Low-severity intermittent dropout | 0.7286 | 0.6526 |

Intermittent dropout at low severity was the hardest condition on both measures. All faults in this evaluation were introduced in software. Performance under naturally occurring degradation remains open.

The [condition table](fault_conditions.csv) reports all 15 conditions. The [repetition-level measurements](repetition_metrics.csv) retain all ten repetition groups. The [bootstrap summary](bootstrap_summary.csv) reports uncertainty over those groups and distinguishes raw localization AP from balanced localization AP.
