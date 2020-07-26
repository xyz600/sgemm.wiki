結果まとめ

## 並び替えた i-k-j loop

```
test passed.
average cpu time: 1043260[us]
Gflops: 6.58699e+10
ideal Gflops: 8.256e+11
rate: 0.0797843

 Performance counter stats for 'system wide':

   914,008,105,369      cycles                                                        (38.39%)
 1,150,611,505,062      instructions              #    1.26  insn per cycle                                              (38.42%)
   227,331,935,531      cache-references                                              (38.45%)
    76,578,857,964      cache-misses              #   33.686 % of all cache refs      (38.48%)
   <not supported>      bus-cycles                                                  
   625,684,929,879      L1-dcache-loads                                               (38.50%)
   106,212,118,358      L1-dcache-load-misses     #   16.98% of all L1-dcache hits    (38.52%)
   <not supported>      LLC-loads                                                   
   <not supported>      LLC-load-misses                                             
    10,771,461,218      L1-icache-loads                                               (38.53%)
       155,977,441      L1-icache-load-misses                                         (38.53%)
    12,219,406,681      dTLB-loads                                                    (38.50%)
       167,581,027      dTLB-load-misses          #    1.37% of all dTLB cache hits   (38.48%)
         6,364,646      iTLB-loads                                                    (38.45%)
         2,862,424      iTLB-load-misses          #   44.97% of all iTLB cache hits   (38.41%)
    58,641,666,644      L1-dcache-prefetches                                          (38.38%)
   <not supported>      L1-dcache-prefetch-misses                                   

      12.771963384 seconds time elapsed
```

## cache blocking

```
test passed.
average cpu time: 845053[us]
Gflops: 8.13197e+10
ideal Gflops: 8.256e+11
rate: 0.0984977

 Performance counter stats for 'system wide':

   758,648,630,456      cycles                                                        (38.46%)
   549,251,215,886      instructions              #    0.72  insn per cycle                                              (38.49%)
   195,518,647,778      cache-references                                              (38.50%)
    79,526,993,347      cache-misses              #   40.675 % of all cache refs      (38.50%)
   <not supported>      bus-cycles                                                  
   445,290,568,522      L1-dcache-loads                                               (38.50%)
    86,301,740,106      L1-dcache-load-misses     #   19.38% of all L1-dcache hits    (38.49%)
   <not supported>      LLC-loads                                                   
   <not supported>      LLC-load-misses                                             
    11,077,163,104      L1-icache-loads                                               (38.45%)
        97,769,553      L1-icache-load-misses                                         (38.45%)
    11,580,779,668      dTLB-loads                                                    (38.45%)
        36,998,756      dTLB-load-misses          #    0.32% of all dTLB cache hits   (38.44%)
         2,920,021      iTLB-loads                                                    (38.43%)
         1,689,875      iTLB-load-misses          #   57.87% of all iTLB cache hits   (38.44%)
    33,302,999,505      L1-dcache-prefetches                                          (38.43%)
   <not supported>      L1-dcache-prefetch-misses                                   

      10.879097748 seconds time elapsed
```

## SIMD 化 + loop unroll

```
test passed.
average cpu time: 717213[us]
Gflops: 9.58146e+10
ideal Gflops: 8.256e+11
rate: 0.116055

 Performance counter stats for 'system wide':

   668,022,592,613      cycles                                                        (38.44%)
   290,531,543,029      instructions              #    0.43  insn per cycle                                              (38.48%)
   162,546,520,036      cache-references                                              (38.52%)
    67,642,251,685      cache-misses              #   41.614 % of all cache refs      (38.56%)
   <not supported>      bus-cycles                                                  
   290,958,647,396      L1-dcache-loads                                               (38.56%)
    74,211,559,377      L1-dcache-load-misses     #   25.51% of all L1-dcache hits    (38.53%)
   <not supported>      LLC-loads                                                   
   <not supported>      LLC-load-misses                                             
     8,581,602,215      L1-icache-loads                                               (38.49%)
       154,691,335      L1-icache-load-misses                                         (38.45%)
    12,666,809,251      dTLB-loads                                                    (38.41%)
       205,798,653      dTLB-load-misses          #    1.62% of all dTLB cache hits   (38.40%)
        10,208,582      iTLB-loads                                                    (38.40%)
         4,357,162      iTLB-load-misses          #   42.68% of all iTLB cache hits   (38.40%)
    25,800,024,188      L1-dcache-prefetches                                          (38.40%)
   <not supported>      L1-dcache-prefetch-misses                                   

       9.481210648 seconds time elapsed
```