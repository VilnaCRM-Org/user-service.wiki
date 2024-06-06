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

Here you will find the results of load tests for each User Service endpoint, with such parameters as requests per second, virtual users, and durations. Results include a table with various metrics and a graph, that shows how execution parameters were changing over time.

Each endpoint was tested for a stress load scenario. You can learn more about it [here](https://grafana.com/docs/k6/latest/testing-guides/test-types/stress-testing/).

To thoroughly evaluate the performance of our User Service under various conditions, we used the following load test settings:
- **Requests per second (rps):** This setting specifies the number of requests sent to the server each second during the test. It helps to simulate the load and measure the system's ability to handle concurrent requests.
- **Virtual users:**  The number of simulated users accessing the service simultaneously. This helps in understanding how the application performs under different levels of user concurrency.
- **Rise duration:** The time period over which the load is gradually increased from zero to the desired number of requests per second or virtual users. This helps to observe how the system scales with increasing load.
- **Plateau duration:**  The time period over which the load is holding the peak load. This helps to monitor the system's ability to handle the constant load gracefully.
- **Fall duration:**  The time period over which the load is gradually decreased back to zero from the peak load. This helps to monitor the system's ability to gracefully handle the reduction in load and ensure there are no residual issues.

### Stress testing

#### REST API
- [Get User](#Get-User-Stress-Test)
- [Get User Collection](#Get-User-Stress-Test)
- [Create User](#Create-User-Stress-Test)
- [Create User Batch](#Create-User-Batch-Stress-Test)
- [Confirm User](#Confirm-User-Stress-Test)
- [Replace User](#Replace-User-Stress-Test)
- [Update User](#Update-User-Stress-Test)
- [Delete User](#Delete-User-Stress-Test)
- [Resend Confirmation Email To User](#Resend-Confirmation-Email-To-User-Stress-Test)
- [OAuth](#OAuth-Stress-Test)

#### GraphQL
- [Get User](#GraphQL-Get-User-Stress-Test)
- [Get User Collection](#GraphQL-Get-User-Collection-Stress-Test)
- [Create User](#GraphQL-Create-User-Stress-Test)
- [Confirm User](#GraphQL-Confirm-User-Stress-Test)
- [Update User](#GraphQL-Update-User-Stress-Test)
- [Delete User](#GraphQL-Delete-User-Stress-Test)
- [Resend Confirmation Email To User](#GraphQL-Resend-Confirmation-Email-To-User-Stress-Test)

### Spike testing

#### REST API
- [Get User](#Get-User-Spike-Test)
- [Get User Collection](#Get-User-Spike-Test)
- [Create User](#Create-User-Spike-Test)
- [Create User Batch](#Create-User-Batch-Spike-Test)
- [Confirm User](#Confirm-User-Spike-Test)
- [Replace User](#Replace-User-Spike-Test)
- [Update User](#Update-User-Spike-Test)
- [Delete User](#Delete-User-Spike-Test)
- [Resend Confirmation Email To User](#Resend-Confirmation-Email-To-User-Spike-Test)
- [OAuth](#OAuth-Spike-Test)

#### GraphQL
- [Get User](#GraphQL-Get-User-Spike-Test)
- [Get User Collection](#GraphQL-Get-User-Collection-Spike-Test)
- [Create User](#GraphQL-Create-User-Spike-Test)
- [Confirm User](#GraphQL-Confirm-User-Spike-Test)
- [Update User](#GraphQL-Update-User-Spike-Test)
- [Delete User](#GraphQL-Delete-User-Spike-Test)
- [Resend Confirmation Email To User](#GraphQL-Resend-Confirmation-Email-To-User-Spike-Test)


### Get User Stress Test

| URI                   | HTTP Method | Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|-----------------------|-------------|------------|-----------|---------------|---------------|------------------|---------------|-------|
| /api/users/{id}       | GET         | 300        |  233      | 300           | 5s            | 20s              | 5s            |  21ms |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/928ad692-f4a0-4acf-b367-a791c7dcf586)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/03ef0999-93b6-4b65-865b-c3bd3e67c174)

[Go back to navigation](#Stress-testing)

### Get User Collection Stress Test

| URI                   | HTTP Method | Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | Users retrieved with each request| P(99) |                        
|-----------------------|-------------|------------|-----------|---------------|---------------|------------------|---------------|----------------------------------|-------|
| /api/users/           | GET         | 300        | 233       | 300           | 5s            | 20s              | 5s            |                         50       |  24ms  |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/c66ce107-a766-484f-a99c-b2d9ffcdbb86)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/db026b34-a1a8-4cfc-ae6b-075a863768f7)

[Go back to navigation](#Stress-testing)

### Create User Stress Test

| URI                   | HTTP Method | Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|-----------------------|-------------|------------|-----------|---------------|---------------|------------------|---------------|-------|
| /api/users            | POST        | 100        | 7.6       | 100           | 5s            | 20s              | 5s            | 13s   |   

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/3363f686-85df-47f1-9df0-08f8d60b4dda)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/aa17eb91-e00a-43eb-99bb-5be151657b8a)

[Go back to navigation](#Stress-testing)

### Create User Batch Stress Test

| URI                   | HTTP Method | Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                           
|-----------------------|-------------|------------|-----------|---------------|---------------|------------------|---------------|-------|
| /api/users/batch      | POST        | 100        | 7.4       | 100           | 5s            | 20s              | 5s            | 14s   |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/7bbd789e-1279-44fc-9f4e-d7457fc33f10)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/36a1aaa9-fbe1-4b8b-a12d-664971a59a63)

[Go back to navigation](#Stress-testing)

### Confirm User Stress Test

| URI                   | HTTP Method | Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|-----------------------|-------------|------------|-----------|---------------|---------------|------------------|---------------|-------|
| /api/users/confirm    | PATCH       | 150        | 1.7       | 150           | 5s            | 20s              | 5s            | 36s   |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/fbe79976-ff24-4b28-b954-0762210a7678)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/f12a247d-2903-4654-819d-35e332df1e17)

[Go back to navigation](#Stress-testing)

### Replace User Stress Test

| URI                   | HTTP Method | Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|-----------------------|-------------|------------|-----------|---------------|---------------|------------------|---------------|-------|
| /api/users/{id}       | PUT         | 150        | 7.5       | 150           | 5s            | 20s              | 5s            | 19s   |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/f58311ca-5d49-40df-b620-57119f8f1832)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/91c5471f-b2cd-4228-a8e9-f11749fe350a)

[Go back to navigation](#Stress-testing)

### Update User Stress Test

| URI                   | HTTP Method | Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|-----------------------|-------------|------------|-----------|---------------|---------------|------------------|---------------|-------|
| /api/users/{id}       | PATCH       | 150        | 7.5       | 150           | 5s            | 20s              | 5s            | 20s   |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/4fa5c7f1-1286-4945-8744-ba1c88c67dcb)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/ea87014d-2fb4-4b2d-a814-509ae45630b1)

[Go back to navigation](#Stress-testing)

### Delete User Stress Test

| URI                   | HTTP Method | Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|-----------------------|-------------|------------|-----------|---------------|---------------|------------------|---------------|-------|
| /api/users/{id}       | DELETE      | 150        | 122       | 150           | 5s            | 20s              | 5s            | 14ms  |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/41b3f897-b2a6-4954-9d02-3cb540740ee6)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/ebfff0da-e73f-49c8-b660-7f600286037f)

[Go back to navigation](#Stress-testing)

### Resend Confirmation Email To User Stress Test

| URI                                             | HTTP Method | Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|-------------------------------------------------|-------------|------------|-----------|---------------|---------------|------------------|---------------|-------|
| /api/users/{id}/resend-confirmation-email       | POST        | 150        | 7.5       | 150           | 5s            | 20s              | 5s            | 19s   |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/605ddbe0-7e74-4d9b-a8f9-70a461011528)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/4697bb98-b4cc-41d0-a7ca-250d4b046120)

[Go back to navigation](#Stress-testing)

### OAuth Stress Test

| URI                    | HTTP Method | Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|------------------------|-------------|------------|-----------|---------------|---------------|------------------|---------------|-------|
| /api/oauth/token       | POST        | 150        |  124      | 150           | 5s            | 20s              | 5s            | 14ms  | 

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/f433e662-f6c7-4ee1-bcd8-96f58af85052)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/706ab936-e8cf-4685-bc16-855d877d6503)

[Go back to navigation](#Stress-testing)

### GraphQL Get User Stress Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|-------|
| 300        | 234       | 300           | 5s            | 20s              | 5s            | 14ms  | 

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/9dd001fb-6aab-4fee-89d3-f1712001b852)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/33210493-ee5f-495e-be1d-7421264687ee)

[Go back to navigation](#Stress-testing)

### GraphQL Get User Collection Stress Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | Users retrieved with each request| P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|----------------------------------|-------|
| 300        | 234       | 300           | 5s            | 20s              | 5s            | 50                               | 22ms  |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/bf1679ee-6ae5-4221-9bc9-db29c84b9c9b)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/d0d3d6ac-819a-4dfd-86a3-e6ff94e49106)

[Go back to navigation](#Stress-testing)

### GraphQL Create User Stress Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|-------|
| 100        | 7.5       | 100           | 5s            | 20s              | 5s            | 13s   | 

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/9724934b-74a1-43ed-ba54-54b16c93cf7c)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/100229e0-1b51-4984-b5fc-0a80bcf23b00)

[Go back to navigation](#Stress-testing)

### GraphQL Confirm User Stress Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|-------|
| 150        | 29        | 150           | 5s            | 20s              | 5s            | 17s   |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/e2c4c71c-52da-4ee4-86b8-66f9465c7edd)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/2660ad2f-11ca-4f54-aa99-a6916042b3f0)

[Go back to navigation](#Stress-testing)

### GraphQL Update User Stress Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|-------|
| 150        | 7.5       | 150           | 5s            | 20s              | 5s            | 19s   |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/91dc91f9-bc2e-4bb1-8706-26d05dfadc01)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/1a0a339e-844f-4ab2-a2fe-d6fc94cb0099)

[Go back to navigation](#Stress-testing)

### GraphQL Delete User Stress Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|-------|
| 150        | 123       | 150           | 5s            | 20s              | 5s            | 14ms  |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/74392904-8b84-49a5-a21a-b7ed372e69a4)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/ed7e14d5-0556-4004-8faf-3f799c41565a)


[Go back to navigation](#Stress-testing)

### GraphQL Resend Confirmation Email To User Stress Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | P(99) |                          
|------------|-----------|---------------|---------------|------------------|---------------|-------|
| 150        |  7.5      | 150           | 5s            | 20s              | 5s            | 19s   |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/6e924bef-3ae4-47df-a01c-74828eb3971d)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/66ed3594-d21b-4b8f-a4a7-2dd4d11708da)


[Go back to navigation](#Stress-testing)

### Get User Spike Test

| URI                   | HTTP Method | Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|-----------------------|-------------|------------|-----------|---------------|----------------|----------------|-------|
| /api/users/{id}       | GET         | 400        | 184       | 400           | 10s            | 10s            | 27ms  |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/1196f4bf-c1a1-4b58-88b1-162f2e9a6c59)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/1bfd5306-36d5-492a-89c0-e0eb7e233e27)

[Go back to navigation](#Spike-testing)

### Get User Collection Spike Test

| URI                   | HTTP Method | Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | Users retrieved with each request| P(99) |                        
|-----------------------|-------------|------------|-----------|---------------|----------------|----------------|----------------------------------|-------|
| /api/users/           | GET         | 400        | 188       | 340           | 10s            | 10s            |                         50       | 14ms  |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/06114806-e0ef-419c-9c12-59f293e5d108)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/7bf799bd-824a-4cdc-9e6b-654327ec8c97)

[Go back to navigation](#Spike-testing)

### Create User Spike Test

| URI                   | HTTP Method | Target RPS | Real RPS  | Virtual Users | Rise Duration | Fall Duration | P(99) |                          
|-----------------------|-------------|------------|-----------|---------------|---------------|---------------|-------|
| /api/users            | POST        | 200        | 7.5       | 200           | 5s            | 5s            | 25s   |   

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/7d433326-e1aa-4bd2-a040-fc0d2c123ff6)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/5034039b-9dcb-4ca8-af7a-272426c1a109)

[Go back to navigation](#Spike-testing)

### Create User Batch Spike Test

| URI                   | HTTP Method | Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                           
|-----------------------|-------------|------------|-----------|---------------|----------------|----------------|-------|
| /api/users/batch      | POST        | 200        | 7.4       | 200           | 10s            | 10s            | 26s   | 

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/cac14e7e-57c2-4d89-ab84-f2353a22e261)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/ca51eabd-af0c-46ae-95e9-d9f9c5e65b3c)

[Go back to navigation](#Spike-testing)

### Confirm User Spike Test

| URI                   | HTTP Method | Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|-----------------------|-------------|------------|-----------|---------------|----------------|----------------|-------|
| /api/users/confirm    | PATCH       | 200        | 1.4       | 200           | 10s            | 10s            | 47s   |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/b1665f85-1c2c-46dd-a3b8-8c47fb084362)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/420ebcd5-9a2f-4d54-a004-717e2e50494e)

[Go back to navigation](#Spike-testing)

### Replace User Spike Test

| URI                   | HTTP Method | Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|-----------------------|-------------|------------|-----------|---------------|----------------|----------------|-------|
| /api/users/{id}       | PUT         | 200        | 7.5       | 200           | 10s            | 10s            | 25s   |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/81529383-b8fd-4e84-9983-fc9b9139b206)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/3fbe7a90-f033-4a36-92a2-07b623948f9e)

[Go back to navigation](#Spike-testing)

### Update User Spike Test

| URI                   | HTTP Method | Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|-----------------------|-------------|------------|-----------|---------------|----------------|----------------|-------|
| /api/users/{id}       | PATCH       | 200        | 7.5       | 200           | 10s            | 10s            | 25s   |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/5dace92e-e50f-4a03-a52b-896e43a6192d)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/99f09c5c-4faf-40ce-a8a7-ebc79e357587)

[Go back to navigation](#Spike-testing)

### Delete User Spike Test

| URI                   | HTTP Method | Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|-----------------------|-------------|------------|-----------|---------------|----------------|----------------|-------|
| /api/users/{id}       | DELETE      | 400        | 183       | 400           | 10s            | 10s            | 39ms  | 

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/4c509ec2-01ad-45ed-a4f7-3a3c1a9c4a13)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/5203a4c0-0db4-4069-870a-4f9b761a3e51)

[Go back to navigation](#Spike-testing)

### Resend Confirmation Email To User Spike Test

| URI                                             | HTTP Method | Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|-------------------------------------------------|-------------|------------|-----------|---------------|----------------|----------------|-------|
| /api/users/{id}/resend-confirmation-email       | POST        | 200        | 7.5       | 200           | 10s            | 10s            | 25s   |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/31ffecb8-0ea4-495f-ab6b-c52f294aca99)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/79726240-7516-4dca-ac9c-dae11639aed3)

[Go back to navigation](#Spike-testing)

### OAuth Spike Test

| URI                    | HTTP Method | Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|------------------------|-------------|------------|-----------|---------------|----------------|----------------|-------|
| /api/oauth/token       | POST        | 400        | 199       | 400           | 10s            | 10s            | 16ms  |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/a3133744-d8ef-42ad-8ba9-e1708cfec361)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/e6e42db1-280e-4ebe-876f-4a1d6a749efa)

[Go back to navigation](#Spike-testing)

### GraphQL Get User Spike Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|------------|-----------|---------------|----------------|----------------|-------|
| 400        | 188       | 400           | 10s            | 10s            | 21ms  |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/0b1eb96c-4390-4dcf-b19d-de4142c4aae1)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/02ae2d96-955e-4a4d-b04b-4dac6de1b00b)

[Go back to navigation](#Spike-testing)

### GraphQL Get User Collection Spike Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | Users retrieved with each request| P(99) |                          
|------------|-----------|---------------|----------------|----------------|----------------------------------|-------|
| 400        | 187       | 400           | 10s            | 10s            |                         50       | 86ma  |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/0ce964e1-bed3-40a4-8ebe-7c670eb20322)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/6176ec10-a3e0-4f29-90b7-7f687f7b027f)

[Go back to navigation](#Spike-testing)

### GraphQL Create User Spike Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|------------|-----------|---------------|----------------|----------------|-------|
| 200        | 7.5       | 200           | 10s            | 10s            | 25s   |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/7dd252ab-77d5-4143-a34e-5b6a1929da77)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/ae0312a9-6f38-414d-97de-fb1f3a6a9061)

[Go back to navigation](#Spike-testing)

### GraphQL Confirm User Spike Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|------------|-----------|---------------|----------------|----------------|-------|
| 200        | 5.5       | 200           | 10s            | 10s            | 46s   |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/eca1295e-b3c8-49e4-8201-3460f7b6fa3b)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/d66db578-90cf-4138-87e9-7bde8fdb6590)

[Go back to navigation](#Spike-testing)

### GraphQL Update User Spike Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|------------|-----------|---------------|----------------|----------------|-------|
| 200        | 7.5       | 200           | 10s            | 10s            | 25s   |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/e2d5f190-ad79-4fec-af3e-a676f56460c9)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/33a8607f-8550-438e-99c9-26e4e8c73d77)

[Go back to navigation](#Spike-testing)

### GraphQL Delete User Spike Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|------------|-----------|---------------|----------------|----------------|-------|
| 400        | 187       | 400           | 10s            | 10s            | 13ms  |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/1afda995-9bb9-4de0-b492-edc0bc9d2943)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/3cbaa334-89e0-4709-af67-d914bf663078)

[Go back to navigation](#Spike-testing)

### GraphQL Resend Confirmation Email To User Spike Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                          
|------------|-----------|---------------|----------------|----------------|-------|
| 200        | 7.5       | 200           | 10s            | 10s            | 25s   |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/2cf40299-2b96-489f-9fa8-e7d9e8a94583)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/a13f285c-a66a-4cb5-9b16-03c6c72eb3da)

[Go back to navigation](#Spike-testing)

Learn more about [[Testing Documentation|Testing-Documentation]].
  