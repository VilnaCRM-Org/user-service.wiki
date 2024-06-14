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

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|------------|-----------|---------------|----------------|----------------|-------|
| 500        | 210       | 500           | 10s            | 10s            |  38ms |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/09561e1d-a513-461d-868b-f2d146504a0c)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/bd1892f3-4279-49cc-bbf3-876f1d794437)

[Go back to navigation](#REST-API)

### Get User Collection Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | Users retrieved with each request| P(99) |                        
|------------|-----------|---------------|----------------|----------------|----------------------------------|-------|
| 500        | 211       | 500           | 10s            | 10s            |                         50       | 142ms |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/00a28bc7-e1d1-46c2-8017-767928d0aa49)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/0c97c970-f7fa-49f9-9407-d30ce7251b66)

[Go back to navigation](#REST-API)

### Create User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99)  |                          
|------------|-----------|---------------|----------------|----------------|--------|
| 400        | 188       | 400           | 10s            | 10s            | 1s     |   

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/f6aaeddc-2e28-41cb-adaf-89af8470634f)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/326ac0b8-1f1b-4b7a-8910-8ad2fd5dd263)

[Go back to navigation](#REST-API)

### Create User Batch Test

| Target RPS | BatchSize | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99)  |                           
|------------|-----------|-----------|---------------|----------------|----------------|--------|
| 150        | 10        | 73        | 150           | 10s            | 10s            | 1s     |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/d8b851e4-552f-482d-a1a0-9aa5895c19e2)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/c62ef27e-0ba8-4401-bb15-0ddfcd798cd1)

[Go back to navigation](#REST-API)

### Confirm User Test

**NOTE:** results of this test are highly influenced by SMTP server performance.

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|------------|-----------|---------------|----------------|----------------|-------|
| 200        | 57        | 200           | 10s            | 10s            | 16s   |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/34be829a-d960-47f5-85aa-4047da0fff0a)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/81207dfa-0826-4ed7-9193-28bc99c882bc)

[Go back to navigation](#REST-API)

### Replace User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|------------|-----------|---------------|----------------|----------------|-------|
| 400        | 187       | 400           | 10s            | 10s            | 1s    |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/7c321d49-60b3-4a5d-b5af-3ca901f162b1)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/8076b18f-1581-496f-837e-7dfc734e583e)

[Go back to navigation](#REST-API)

### Update User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|------------|-----------|---------------|----------------|----------------|-------|
| 400        | 175       | 400           | 10s            | 10s            | 1s    |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/0afd879b-9ba6-4ce5-94c0-e7b6c105ccce)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/49bfaf12-f3e8-49ec-9c3a-0f1094d0ad7d)

[Go back to navigation](#REST-API)

### Delete User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  |  Fall Duration | P(99) |                          
|------------|-----------|---------------|----------------|----------------|-------|
| 500        | 205       | 500           | 10s            | 10s            | 17ms  |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/395ddf03-459a-40c5-8ae2-e8b2617b088c)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/3b002525-233d-4787-9656-13efa6f3c3f2)

[Go back to navigation](#REST-API)

### Resend Confirmation Email To User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|------------|-----------|---------------|----------------|----------------|-------|
| 400        | 187       | 400           | 10s            | 10s            | 120ms |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/60ef0186-fe44-40ef-b27e-bdcb4d11e1f3)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/927c4f0d-1a52-4b5a-9715-165039a0c634)

[Go back to navigation](#REST-API)

### OAuth Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|------------|-----------|---------------|----------------|----------------|-------|
| 400        |  198      | 400           | 10s            | 10s            | 14ms  | 

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/e67d2ebd-5938-4fc2-bc68-e0c25840ce04)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/feb86599-52eb-4762-bb68-5629347077a1)

[Go back to navigation](#REST-API)

### GraphQL Get User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|------------|-----------|---------------|----------------|----------------|-------|
| 500        | 187       | 500           | 10s            | 10s            | 259ms | 

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/2261b428-7d88-467c-8fea-d6f5bd18655d)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/1986dc6b-ff4a-466d-8b61-0b9f88312724)

[Go back to navigation](#REST-API)

### GraphQL Get User Collection Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | Users retrieved with each request| P(99) |                          
|------------|-----------|---------------|----------------|----------------|----------------------------------|-------|
| 500        | 212       | 500           | 10s            | 10s            | 50                               | 402ms |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/5c820e41-d8a7-40eb-9e29-981a09181ff6)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/735d9ca5-2bb5-48b6-8622-23fb9acaed5f)

[Go back to navigation](#REST-API)

### GraphQL Create User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|------------|-----------|---------------|----------------|----------------|-------|
| 400        | 198       | 400           | 10s            | 10s            | 1s    | 

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/3ae47228-8249-46bb-8b73-221b257352d8)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/f9dd91b1-c1fa-4cc2-b6d2-398352236966)

[Go back to navigation](#REST-API)

### GraphQL Confirm User Test

**NOTE:** results of this test are highly influenced by SMTP server performance.

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|------------|-----------|---------------|----------------|----------------|-------|
| 200        | 72        | 200           | 10s            | 10s            | 14s   |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/fa665907-7b36-4ae1-be1d-d0b47816d098)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/acc2fea4-6490-4e07-be28-c9cb29375f89)

[Go back to navigation](#REST-API)

### GraphQL Update User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|------------|-----------|---------------|----------------|----------------|-------|
| 350        | 161       | 350           | 10s            | 10s            | 1s    |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/c006c813-9f39-4181-88dc-a67905e9593a)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/69e93b44-2fdc-4002-a36b-a591bf45d997)

[Go back to navigation](#REST-API)

### GraphQL Delete User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|------------|-----------|---------------|----------------|----------------|-------|
| 500        | 205       | 500           | 10s            | 10s            | 17ms  |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/14f60e48-cba3-416e-b288-bd65b87baad5)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/2a9e9804-19c1-41d7-aa0c-46d35c7d7b28)

[Go back to navigation](#REST-API)

### GraphQL Resend Confirmation Email To User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|------------|-----------|---------------|----------------|----------------|-------|
| 400        | 187       | 400           | 10s            | 10s            | 120ms |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/ea418962-6e77-4e7b-b07f-6d62e88d9771)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/747266cd-030b-4dcf-a659-530884713e81)

[Go back to navigation](#REST-API)

Learn more about [[Testing Documentation|Testing-Documentation]].
  