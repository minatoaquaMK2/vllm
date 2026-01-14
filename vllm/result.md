测试命令
vllm bench serve \
  --backend vllm \
  --model MiniMaxAI/MiniMax-M2 \
  --endpoint /v1/completions \
  --dataset-name random \
  --random-input 2048 \
  --random-output 1024 \
  --max-concurrency 10 \
  --num-prompt 100 


优化前 

============ Serving Benchmark Result ============                                                                  
Successful requests:                     100                                                                        
Failed requests:                         0                                                                          
Maximum request concurrency:             10                                                                         
Benchmark duration (s):                  169.77                                                                     
Total input tokens:                      204800                                                                     
Total generated tokens:                  94088                                                                      
Request throughput (req/s):              0.59                                                                       
Output token throughput (tok/s):         554.22                                                                     
Peak output token throughput (tok/s):    620.00                                                                     
Peak concurrent requests:                19.00                                                                      
Total Token throughput (tok/s):          1760.57                                                                    
---------------Time to First Token----------------                                                                  
Mean TTFT (ms):                          304.97                                                                     
Median TTFT (ms):                        124.20                                                                     
P99 TTFT (ms):                           1529.19                                                                    
-----Time per Output Token (excl. 1st token)------                                                                  
Mean TPOT (ms):                          16.94                                                                      
Median TPOT (ms):                        17.00                                                                      
P99 TPOT (ms):                           17.58                                                                      
---------------Inter-token Latency----------------                                                                  
Mean ITL (ms):                           16.94                                                                      
Median ITL (ms):                         16.57                                                                      
P99 ITL (ms):                            18.09                                                                      
==================================================

优化后

============ Serving Benchmark Result ============                                                                  
Successful requests:                     100                                                                        
Failed requests:                         0                                                                          
Maximum request concurrency:             10                                                                         
Benchmark duration (s):                  166.22                                                                     
Total input tokens:                      204800                                                                     
Total generated tokens:                  94218                                                                      
Request throughput (req/s):              0.60                                                                       
Output token throughput (tok/s):         566.84                                                                     
Peak output token throughput (tok/s):    650.00                                                                     
Peak concurrent requests:                20.00                                                                      
Total Token throughput (tok/s):          1798.96                                                                    
---------------Time to First Token----------------                                                                  
Mean TTFT (ms):                          258.76                                                                     
Median TTFT (ms):                        161.44                                                                     
P99 TTFT (ms):                           1569.77                                                                    
-----Time per Output Token (excl. 1st token)------                                                                  
Mean TPOT (ms):                          16.39                                                                      
Median TPOT (ms):                        16.36                                                                      
P99 TPOT (ms):                           17.60                                                                      
---------------Inter-token Latency----------------                                                                  
Mean ITL (ms):                           16.35                                                                      
Median ITL (ms):                         15.90                                                                      
P99 ITL (ms):                            17.54                                                                      
==================================================