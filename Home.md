結果まとめ

## cache blocking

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

## Register Blocking(2 x 8)

```
average cpu time: 301465[us]
Gflops: 2.27952e+11
ideal Gflops: 8.256e+11
rate: 0.276104

 Performance counter stats for 'system wide':

   304,193,916,417      cycles                                                        (38.48%)
   375,773,700,289      instructions              #    1.24  insn per cycle                                              (38.52%)
    43,163,538,850      cache-references                                              (38.52%)
     7,753,269,477      cache-misses              #   17.963 % of all cache refs      (38.49%)
   <not supported>      bus-cycles                                                  
   186,090,125,826      L1-dcache-loads                                               (38.49%)
    26,425,169,601      L1-dcache-load-misses     #   14.20% of all L1-dcache hits    (38.48%)
   <not supported>      LLC-loads                                                   
   <not supported>      LLC-load-misses                                             
     6,990,624,021      L1-icache-loads                                               (38.42%)
        49,231,217      L1-icache-load-misses                                         (38.40%)
     6,995,231,351      dTLB-loads                                                    (38.45%)
       190,535,941      dTLB-load-misses          #    2.72% of all dTLB cache hits   (38.46%)
         2,288,954      iTLB-loads                                                    (38.45%)
           807,395      iTLB-load-misses          #   35.27% of all iTLB cache hits   (38.45%)
     9,628,982,011      L1-dcache-prefetches                                          (38.48%)
   <not supported>      L1-dcache-prefetch-misses                                   

       5.361694876 seconds time elapsed
```

## register blocking (3 x 4 + 3 x 4 + 2 x 4)

```
average cpu time: 191344[us]
Gflops: 3.59141e+11
ideal Gflops: 8.256e+11
rate: 0.435006

 Performance counter stats for 'system wide':

   201,780,994,737      cycles                                                        (38.28%)
   215,491,302,621      instructions              #    1.07  insn per cycle                                              (38.40%)
    50,007,300,436      cache-references                                              (38.47%)
     1,411,449,035      cache-misses              #    2.822 % of all cache refs      (38.56%)
   <not supported>      bus-cycles                                                  
    83,121,940,821      L1-dcache-loads                                               (38.66%)
    30,106,904,825      L1-dcache-load-misses     #   36.22% of all L1-dcache hits    (38.74%)
   <not supported>      LLC-loads                                                   
   <not supported>      LLC-load-misses                                             
     4,550,269,673      L1-icache-loads                                               (38.69%)
        16,232,673      L1-icache-load-misses                                         (38.61%)
     9,119,964,149      dTLB-loads                                                    (38.53%)
        95,808,118      dTLB-load-misses          #    1.05% of all dTLB cache hits   (38.43%)
         1,159,233      iTLB-loads                                                    (38.35%)
           593,674      iTLB-load-misses          #   51.21% of all iTLB cache hits   (38.26%)
    11,622,080,818      L1-dcache-prefetches                                          (38.27%)
   <not supported>      L1-dcache-prefetch-misses                                   

       4.394350111 seconds time elapsed
```