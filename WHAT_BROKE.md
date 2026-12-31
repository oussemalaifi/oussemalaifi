# What broke

Three things that went wrong in my projects, what caused them, and what I changed.

## Canada was labelled a fragile state

**Project**: [GeoPoliScope](https://github.com/oussemalaifi/GeoPoliScope)

**What happened.** The clustering chart put Canada and Australia under "Fragile & Conflict-Affected", and Syria under "Transitional". The documentation also promised five groups when the model had found two.

**Why.** KMeans gives its groups arbitrary numbers. My code tied a fixed name to each number, so the names landed on the wrong groups. Nothing crashed, and the chart looked fine until someone read the country names.

**What I changed.** Groups are now ranked by their average governance level, and the names come from that ranking. I rewrote the documentation from what the code really produces, and stated at the top that the data is simulated.

**What I kept from it.** A chart can be wrong without any error message. Before I share a result, I look for a few cases whose answer I already know.

## The fact table would not load

**Project**: [Sales data warehouse](https://github.com/oussemalaifi/datawarehouse-ventes), with Amin Amri

**What happened.** Talend loaded the dimension tables, but the sales fact table kept failing.

**Why.** Foreign keys were checked against dimensions that were not loaded yet, a date column did not match the integer key it pointed to, and the CSV file used a different separator from the one expected.

**What we changed.** We loaded the dimensions first, turned the date into a numeric key, and aligned the separator. For the fact table, we dropped Talend and used a SQL extract imported into PostgreSQL.

**What I kept from it.** Finishing with two simple tools is better than being stuck with one. We wrote the workaround in the report instead of hiding it.

## The model needed one more birthday

**Project**: [Child growth screening](https://github.com/oussemalaifi/child-growth-analysis), with Mell Obissa and Remède Mouania-Mafoukou

**What happened.** Our first model used each child's height and weight at ages 3, 9 and 15. It misclassified 95 children out of 8,756.

**Why.** At 15, boys and girls differ by about 7 cm on average. At 16, the gap is 10 cm. We were stopping just before the signal became clear.

**What we changed.** We compared three sets of ages with the same cross-validation, and kept 8, 12 and 16. In that comparison, errors fell from 95 to 1.

**What I kept from it.** Choosing the right moment to measure helped far more than switching between our four best methods.

[Back to my profile](https://github.com/oussemalaifi)
