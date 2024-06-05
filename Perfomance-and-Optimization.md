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

### REST API
- [Get User](#Get-User)
- [Get User Collection](#Get-User-Collection)
- [Create User](#Create-User)
- [Create User Batch](#Create-User-Batch)
- [Confirm User](#Confirm-User)
- [Replace User](#Replace-User)
- [Update User](#Update-User)
- [Delete User](#Delete-User)
- [Resend Confirmation Email To User](#Resend-Confirmation-Email-To-User)
- [OAuth](#OAuth)

### GraphQL
- [Get User](#GraphQL-Get-User)
- [Get User Collection](#GraphQL-Get-User-Collection)
- [Create User](#GraphQL-Create-User)
- [Confirm User](#GraphQL-Confirm-User)
- [Update User](#GraphQL-Update-User)
- [Delete User](#GraphQL-Delete-User)
- [Resend Confirmation Email To User](#GraphQL-Resend-Confirmation-Email-To-User)

### Get User

| URI                   | HTTP Method | Target RPS | Virtual Users | Rise Duration | Plateau Duration | Fall Duration |                          
|-----------------------|-------------|------------|---------------|---------------|------------------|---------------|
| /api/users/{id}       | GET         | 300        | 300           | 5s            | 20s              | 5s            |     

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/d7cbe99b-0bc8-463b-8dcc-9522d454f858)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/c19d3538-f5b2-4dce-9a86-5551acdb094c)

[Go back to navigation](#REST-API)

### Get User Collection

| URI                   | HTTP Method | Target RPS | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | Users retrieved with each request|                          
|-----------------------|-------------|------------|---------------|---------------|------------------|---------------|----------------------------------|
| /api/users/           | GET         | 300        | 300           | 5s            | 20s              | 5s            |                         50       |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/2a60da98-0060-4d4b-b32c-66234e7ba518)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/db799906-c642-4483-9cbe-ab27a451c7de)

[Go back to navigation](#REST-API)

### Create User

| URI                   | HTTP Method | Target RPS | Virtual Users | Rise Duration | Plateau Duration | Fall Duration |                          
|-----------------------|-------------|------------|---------------|---------------|------------------|---------------|
| /api/users            | POST        | 100        | 100           | 5s            | 20s              | 5s            |   

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/65a8acd9-2e90-42fb-9387-3cf59d32eca6)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/d2ef40e6-b4b1-41a7-b031-4465372f831b)

[Go back to navigation](#REST-API)

### Create User Batch

| URI                   | HTTP Method | Target RPS | Virtual Users | Rise Duration | Plateau Duration | Fall Duration |                          
|-----------------------|-------------|------------|---------------|---------------|------------------|---------------|
| /api/users/batch      | POST        | 100        | 100           | 5s            | 20s              | 5s            |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/78c85751-8109-4ccf-80f8-f82edb87c890)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/6445bfb6-07be-4260-bdd8-0615079d7c2e)

[Go back to navigation](#REST-API)

### Confirm User

| URI                   | HTTP Method | Target RPS | Virtual Users | Rise Duration | Plateau Duration | Fall Duration |                          
|-----------------------|-------------|------------|---------------|---------------|------------------|---------------|
| /api/users/confirm    | PATCH       | 150        | 150           | 5s            | 20s              | 5s            |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/45a0dc2b-6877-4922-8c8b-22b28dfa755a)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/e5814936-00d9-495d-a800-6c7b65f04b61)

[Go back to navigation](#REST-API)

### Replace User

| URI                   | HTTP Method | Target RPS | Virtual Users | Rise Duration | Plateau Duration | Fall Duration |                          
|-----------------------|-------------|------------|---------------|---------------|------------------|---------------|
| /api/users/{id}       | PUT         | 150        | 150           | 5s            | 20s              | 5s            |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/0e1303d2-3035-47f6-a6aa-17137682fb89)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/23bb8aaf-b66a-4e1a-a70c-f8e05449a486)

[Go back to navigation](#REST-API)

### Update User

| URI                   | HTTP Method | Target RPS | Virtual Users | Rise Duration | Plateau Duration | Fall Duration |                          
|-----------------------|-------------|------------|---------------|---------------|------------------|---------------|
| /api/users/{id}       | PATCH       | 150        | 150           | 5s            | 20s              | 5s            |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/45b264c6-46c9-43d7-b48a-9d42bd0e34d0)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/e72e341f-d688-405c-8962-6881a48f0052)

[Go back to navigation](#REST-API)

### Delete User

| URI                   | HTTP Method | Target RPS | Virtual Users | Rise Duration | Plateau Duration | Fall Duration |                          
|-----------------------|-------------|------------|---------------|---------------|------------------|---------------|
| /api/users/{id}       | DELETE      | 150        | 150           | 5s            | 20s              | 5s            |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/f75fac33-215f-4c88-9d2b-26d71712a9a2)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/aa0a8e54-7e6a-4df5-9a9b-532f6779ce72)

[Go back to navigation](#REST-API)

### Resend Confirmation Email To User

| URI                                             | HTTP Method | Target RPS | Virtual Users | Rise Duration | Plateau Duration | Fall Duration |                          
|-------------------------------------------------|-------------|------------|---------------|---------------|------------------|---------------|
| /api/users/{id}/resend-confirmation-email       | POST        | 150        | 150           | 5s            | 20s              | 5s            |  

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/1d159067-07e7-4ad9-9e07-f7aacd3ed62d)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/91a73b2c-53a4-4d86-974e-8f0ffaa3056a)

[Go back to navigation](#REST-API)

### OAuth

| URI                    | HTTP Method | Target RPS | Virtual Users | Rise Duration | Plateau Duration | Fall Duration |                          
|------------------------|-------------|------------|---------------|---------------|------------------|---------------|
| /api/oauth/token       | POST        | 150        | 150           | 5s            | 20s              | 5s            | 

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/1d7f98c0-f8fa-4326-a059-5842bdfe68ca)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/428503dd-3614-4792-bb7a-516cf03ffa4a)

[Go back to navigation](#REST-API)

### GraphQL Get User

| Target RPS | Virtual Users | Rise Duration | Plateau Duration | Fall Duration |                          
|------------|---------------|---------------|------------------|---------------|
| 300        | 300           | 5s            | 20s              | 5s            | 

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/f0faeae7-b761-4c3b-8f1d-6eceb22c24aa)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/3e812a6f-a2da-42d4-9cfc-56c2ca919b3f)

[Go back to navigation](#REST-API)

### GraphQL Get User Collection

| Target RPS | Virtual Users | Rise Duration | Plateau Duration | Fall Duration | Users retrieved with each request|                          
|------------|---------------|---------------|------------------|---------------|----------------------------------|
| 300        | 300           | 5s            | 20s              | 5s            |                         50       |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/92a85626-421a-4c2b-ba58-265c653a5c12)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/7909c808-29e3-4d10-829e-2870f39b5b94)

[Go back to navigation](#REST-API)

### GraphQL Create User

| Target RPS | Virtual Users | Rise Duration | Plateau Duration | Fall Duration |                          
|------------|---------------|---------------|------------------|---------------|
| 100        | 100           | 5s            | 20s              | 5s            | 

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/8e731bf1-f1a3-4567-b508-cee1770731da)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/3905ccd0-1fc8-48e8-8b65-59bfdf9dafb3)

[Go back to navigation](#REST-API)

### GraphQL Confirm User

| Target RPS | Virtual Users | Rise Duration | Plateau Duration | Fall Duration |                          
|------------|---------------|---------------|------------------|---------------|
| 150        | 150           | 5s            | 20s              | 5s            |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/90db7e5d-eb92-4890-9bf9-ea5ceb39cbe1)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/f9837994-d108-492a-8de9-00403cb8ffbb)

[Go back to navigation](#REST-API)

### GraphQL Update User

| Target RPS | Virtual Users | Rise Duration | Plateau Duration | Fall Duration |                          
|------------|---------------|---------------|------------------|---------------|
| 150        | 150           | 5s            | 20s              | 5s            |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/e8d4cf67-83b3-4775-a778-01aeac1eb367)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/12edb4ee-c855-4511-97f4-862f3c1a00d7)

[Go back to navigation](#REST-API)

### GraphQL Delete User

| Target RPS | Virtual Users | Rise Duration | Plateau Duration | Fall Duration |                          
|------------|---------------|---------------|------------------|---------------|
| 150        | 150           | 5s            | 20s              | 5s            |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/5558dc80-c8b8-4a7f-8604-44c94c9d14e0)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/1cef0bd8-9f9e-47d8-a89e-221b1e9b2b18)

[Go back to navigation](#REST-API)

### GraphQL Resend Confirmation Email To User

| Target RPS | Virtual Users | Rise Duration | Plateau Duration | Fall Duration |                          
|------------|---------------|---------------|------------------|---------------|
| 150        | 150           | 5s            | 20s              | 5s            |

![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/767cd20a-cae1-4047-8551-7dfbd11187f8)
![image](https://github.com/VilnaCRM-Org/user-service/assets/81823080/2be1c878-13da-4582-88be-2bb834287254)

[Go back to navigation](#REST-API)

Learn more about [[Testing Documentation|Testing-Documentation]].
  