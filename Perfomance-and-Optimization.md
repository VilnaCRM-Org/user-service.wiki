Welcome to the **Performance and Optimization** GitHub page, which is dedicated to showcasing our comprehensive approach to enhancing the efficiency and speed of our User Service application. Our goal is to share insights, methodologies, and results from rigorous testing and optimization processes to help developers achieve peak performance in their own applications.

## Testing Environment

To ensure our User Service is optimized for high performance, we conducted extensive tests using a variety of hardware components. This allowed us to identify bottlenecks, optimize code, and achieve significant performance improvements. Below are the details of the hardware and software components used in our testing environment:

### Server Specifications:
- **CPU:** AMD Ryzen 7 7700X (8 cores, 16 threads, 4.5 GHz)
- **Memory:** 32 GB DDR5 RAM
- **Storage:** 1 TB NVMe SSD

### Software Specifications:
- **Operating System:** Ubuntu 24.04 LTS
- **User Service Version:** 1.0.0
- **Database:** MariaDB 11.4
- **Load Testing Tools:** Grafana K6

## Benchmarks 

Here you will find the results of load tests for each User Service endpoint, with a graph, that shows how execution parameters were changing over time for different load scenarios. Also, the metric for Spike testing will be provided, alongside a table, that will show the most important of them.

Each endpoint was tested for smoke, average, stress, and spike load scenarios. You can learn more about them [here](https://grafana.com/docs/k6/latest/testing-guides/test-types/). 
Also, you can find HTML files with load test reports [here](https://github.com/VilnaCRM-Org/user-service/tree/main/.github/loadTestReports)

The most important metrics for each test, which you'll find in tables include:
- **Target rps:** This number specifies the max requests per second rate, that will be reached during the test.
- **Real rps:** This number specifies the average requests per second rate, that was reached during a testing scenario.
- **Virtual users:**  The number of simulated users accessing the service simultaneously. This helps in understanding how the application performs under different levels of user concurrency.
- **Rise duration:** The time period over which the load is gradually increased from zero to the desired number of requests per second or virtual users. This helps to observe how the system scales with increasing load.
- **Plateau duration:**  The time period over which the load is holding the peak load. This helps to monitor the system's ability to handle the constant load gracefully.
- **Fall duration:** The time period over which the load is gradually decreased back to zero from the peak load. This helps to monitor the system's ability to gracefully handle the reduction in load and ensure there are no residual issues.
- **P(99):** This number specifies the time, which it took for 99% of requests to receive a successful response. 

### REST API
- [Get User](#Get-User-Test)
- [Get User Collection](#Get-User-Test)
- [Create User](#Create-User-Test)
- [Create User Batch](#Create-User-Batch-Test)
- [Confirm User](#Confirm-User-Test)
- [Replace User](#Replace-User-Test)
- [Update User](#Update-User-Test)
- [Delete User](#Delete-User-Test)
- [Resend Confirmation Email To User](#Resend-Confirmation-Email-To-User-Test)
- [OAuth](#OAuth-Test)

### GraphQL
- [Get User](#GraphQL-Get-User-Test)
- [Get User Collection](#GraphQL-Get-User-Collection-Test)
- [Create User](#GraphQL-Create-User-Test)
- [Confirm User](#GraphQL-Confirm-User-Test)
- [Update User](#GraphQL-Update-User-Test)
- [Delete User](#GraphQL-Delete-User-Test)
- [Resend Confirmation Email To User](#GraphQL-Resend-Confirmation-Email-To-User-Test)


### Get User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|-------|
| 300        |  233      | 300           | 5s            | 20s              | 5s            |  12ms |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/09561e1d-a513-461d-868b-f2d146504a0c)

[Go back to navigation](#REST-API)

### Get User Collection Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | Users retrieved with each request| P(99) |                        
|------------|-----------|---------------|---------------|------------------|---------------|----------------------------------|-------|
| 300        | 233       | 300           | 5s            | 20s              | 5s            |                         50       | 20ms  |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/00a28bc7-e1d1-46c2-8017-767928d0aa49)

[Go back to navigation](#REST-API)

### Create User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99)  |                          
|------------|-----------|---------------|---------------|------------------|---------------|--------|
| 100        | 7.6       | 100           | 5s            | 20s              | 5s            | 86ms   |   

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/f6aaeddc-2e28-41cb-adaf-89af8470634f)

[Go back to navigation](#REST-API)

### Create User Batch Test

| Target RPS | BatchSize | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99)  |                           
|------------|-----------|-----------|---------------|---------------|------------------|---------------|--------|
| 100        | 10        | 7.4       | 100           | 5s            | 20s              | 5s            | 43ьы   |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/d8b851e4-552f-482d-a1a0-9aa5895c19e2)

[Go back to navigation](#REST-API)

### Confirm User Test

**NOTE:** results of this test are highly influenced by SMTP server performance.

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|-------|
| 150        | 1.7       | 150           | 5s            | 20s              | 5s            | 36s   |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/34be829a-d960-47f5-85aa-4047da0fff0a)


[Go back to navigation](#REST-API)

### Replace User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|-------|
| 150        | 7.5       | 150           | 5s            | 20s              | 5s            | 19s   |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/7c321d49-60b3-4a5d-b5af-3ca901f162b1)


[Go back to navigation](#REST-API)

### Update User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|-------|
| 150        | 7.5       | 150           | 5s            | 20s              | 5s            | 20s   |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/0afd879b-9ba6-4ce5-94c0-e7b6c105ccce)


[Go back to navigation](#REST-API)

### Delete User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|-------|
| 150        | 122       | 150           | 5s            | 20s              | 5s            | 14ms  |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/395ddf03-459a-40c5-8ae2-e8b2617b088c)


[Go back to navigation](#REST-API)

### Resend Confirmation Email To User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|-------|
| 150        | 7.5       | 150           | 5s            | 20s              | 5s            | 19s   |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/60ef0186-fe44-40ef-b27e-bdcb4d11e1f3)


[Go back to navigation](#REST-API)

### OAuth Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|-------|
| 150        |  124      | 150           | 5s            | 20s              | 5s            | 14ms  | 

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/e67d2ebd-5938-4fc2-bc68-e0c25840ce04)


[Go back to navigation](#REST-API)

### GraphQL Get User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|-------|
| 300        | 234       | 300           | 5s            | 20s              | 5s            | 14ms  | 

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/2261b428-7d88-467c-8fea-d6f5bd18655d)


[Go back to navigation](#REST-API)

### GraphQL Get User Collection Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | Users retrieved with each request| P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|----------------------------------|-------|
| 300        | 234       | 300           | 5s            | 20s              | 5s            | 50                               | 22ms  |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/5c820e41-d8a7-40eb-9e29-981a09181ff6)


[Go back to navigation](#REST-API)

### GraphQL Create User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|-------|
| 100        | 7.5       | 100           | 5s            | 20s              | 5s            | 13s   | 

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/3ae47228-8249-46bb-8b73-221b257352d8)


[Go back to navigation](#REST-API)

### GraphQL Confirm User Test

**NOTE:** results of this test are highly influenced by SMTP server performance.

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|-------|
| 150        | 29        | 150           | 5s            | 20s              | 5s            | 17s   |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/fa665907-7b36-4ae1-be1d-d0b47816d098)


[Go back to navigation](#REST-API)

### GraphQL Update User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|-------|
| 150        | 7.5       | 150           | 5s            | 20s              | 5s            | 19s   |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/c006c813-9f39-4181-88dc-a67905e9593a)

[Go back to navigation](#REST-API)

### GraphQL Delete User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|-------|
| 150        | 123       | 150           | 5s            | 20s              | 5s            | 14ms  |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/14f60e48-cba3-416e-b288-bd65b87baad5)


[Go back to navigation](#REST-API)

### GraphQL Resend Confirmation Email To User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|-------|
| 150        |  7.5      | 150           | 5s            | 20s              | 5s            | 19s   |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/ea418962-6e77-4e7b-b07f-6d62e88d9771)


[Go back to navigation](#REST-API)

Learn more about [[Testing Documentation|Testing-Documentation]].
  