Analysed performance just before we start branching based on probability. Results based on commit #7203389, release build.

![](images/frac_passing_critical.svg)

![](image/scached_evals.svg)

![](images/evals_per_move.svg)

![](images/moves_per_sec.svg)
<!-- <img src="passing_critical.svg" alt="Frac passing critical graph" width="200"/> -->

#### Conclusions:
Depth is critical to performance, but really slows things down. I think good gains from tree pruning should be achievable.

Each extra generation roughly makes 10x slower.

### 1000 games, gen 1:
```json
Average total: 16228.1
{
    "boardTotal": 16228.054000000042,
    "cacheHitsPerGen": [
        12.590999999999962
    ],
    "cacheMissesPerGen": [
        3778.209000000003
    ],
    "cachedEvals": 12.54699999999996,
    "cachedEvalsPerGen": [
        12.54699999999996
    ],
    "leafEvals": 3762.3070000000002,
    "moves": 148.75400000000005,
    "nodesPerGen": [
        3790.8000000000006
    ],
    "passedCriticalPoint": 0.08300000000000006,
    "score": 4381.155999999998,
    "timeTaken": 0.18304872600000016,
    "totalEvals": 3774.854000000003,
    "totalEvalsPerGen": [
        3774.854000000003
    ]
}
Evaluations/s: 20553.6, moves/s: 812.647
Overall leaf evals fraction: 0.996676
Per generation:
  Gen 0 > cache hits: 0.00332146, cached evals: 0.00332384, evals per node: 0.995794
Passing critical point: 0.083
```

### 500 games, gen 2:
```json
Average total: 16327.3
{
    "boardTotal": 16327.272000000006,
    "cacheHitsPerGen": [
        66649.19000000003,
        14.56799999999996
    ],
    "cacheMissesPerGen": [
        69797.62200000002,
        4898.056
    ],
    "cachedEvals": 68333.064,
    "cachedEvalsPerGen": [
        67979.89799999993,
        353.16600000000005
    ],
    "leafEvals": 69509.74399999999,
    "moves": 198.18399999999983,
    "nodesPerGen": [
        136446.81200000006,
        4912.624000000001
    ],
    "passedCriticalPoint": 0.18400000000000014,
    "score": 8564.680000000004,
    "timeTaken": 2.413578301999999,
    "totalEvals": 137842.8080000001,
    "totalEvalsPerGen": [
        137489.64199999985,
        137842.8080000001
    ]
}
Evaluations/s: 28799.5, moves/s: 82.1121
Overall leaf evals fraction: 0.504268
Per generation:
  Gen 0 > cache hits: 0.488463, cached evals: 0.494437, evals per node: 1.00764
  Gen 1 > cache hits: 0.00296542, cached evals: 0.00256209, evals per node: 28.0589
Passing critical point: 0.184
```

### 300 games, gen 3:

```json
Average total: 16360.8
{
    "boardTotal": 16360.813333333339,
    "cacheHitsPerGen": [
        1213502.4800000007,
        67642.13,
        13.566666666666658
    ],
    "cacheMissesPerGen": [
        862232.7200000003,
        74282.99000000002,
        5148.0133333333315
    ],
    "cachedEvals": 4240761.793333332,
    "cachedEvalsPerGen": [
        1601275.9933333332,
        2625479.95,
        14005.849999999997
    ],
    "leafEvals": 859092.4833333336,
    "moves": 211.04666666666662,
    "nodesPerGen": [
        2075735.2000000004,
        141925.12000000002,
        5161.580000000001
    ],
    "passedCriticalPoint": 0.27333333333333315,
    "score": 11550.866666666667,
    "timeTaken": 28.517989866666664,
    "totalEvals": 5099854.276666666,
    "totalEvalsPerGen": [
        2460368.4766666675,
        5085848.426666669,
        5099854.276666666
    ]
}
Evaluations/s: 30124.6, moves/s: 7.40047
Overall leaf evals fraction: 0.168454
Per generation:
  Gen 0 > cache hits: 0.584613, cached evals: 0.650828, evals per node: 1.1853
  Gen 1 > cache hits: 0.476604, cached evals: 0.516232, evals per node: 35.8347
  Gen 2 > cache hits: 0.00262839, cached evals: 0.00274632, evals per node: 988.041
Passing critical point: 0.273333
```

## 200 games, gen 4
(Did these with 6 threads, the rest were with 5. Notice that my CPU was 100% with CLion also chugging. Moves/s might not be 100% accuract.)
```json
Average total: 16383
{
    "boardTotal": 16382.989999999998,
    "cacheHitsPerGen": [
        15585330.560000012,
        1213457.8099999998,
        67445.99,
        13.999999999999998
    ],
    "cacheMissesPerGen": [
        8743168.110000001,
        887262.5300000003,
        76683.49999999999,
        5379.119999999997
    ],
    "cachedEvals": 290510263.7699999,
    "cachedEvalsPerGen": [
        35139576.16000001,
        90736216.92500003,
        163264728.70500013,
        1369741.9800000007
    ],
    "leafEvals": 8706013.775,
    "moves": 226.69500000000014,
    "nodesPerGen": [
        24328498.670000013,
        2100720.34,
        144129.48999999996,
        5393.120000000003
    ],
    "passedCriticalPoint": 0.3800000000000002,
    "score": 15251.920000000002,
    "timeTaken": 344.65848474,
    "totalEvals": 299216277.5450001,
    "totalEvalsPerGen": [
        43845589.93499999,
        134581806.85999998,
        297846535.56499994,
        299216277.5450001
    ]
}
Evaluations/s: 25259.8, moves/s: 0.657738
Overall leaf evals fraction: 0.0290961
Per generation:
  Gen 0 > cache hits: 0.64062, cached evals: 0.801439, evals per node: 1.80223
  Gen 1 > cache hits: 0.577639, cached evals: 0.674209, evals per node: 64.0646
  Gen 2 > cache hits: 0.467954, cached evals: 0.548151, evals per node: 2066.52
  Gen 3 > cache hits: 0.0025959, cached evals: 0.00457777, evals per node: 55481.1
Passing critical point: 0.38
```
