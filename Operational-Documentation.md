This document outlines the operational security practices adopted by our team to ensure the integrity and confidentiality of the data managed by the User Service. Our commitment to security involves a comprehensive approach, addressing potential vulnerabilities and protecting our user's information.

## Security Practices

### Sensitive Data Handling

#### Passwords

Passwords are hashed using the bcrypt hashing algorithm provided by the [Symfony Security Bundle](https://symfony.com/doc/current/security.html#registering-the-user-hashing-passwords), which is known for its resistance to brute-force attacks and adaptive cost, making it suitable for securely storing passwords.

Bcrypt offers strong cryptographic durability, balancing between security and performance. Its adaptive cost factor determines the computational effort required for hashing, providing resistance against brute-force attacks while maintaining efficient performance.

You can find our config for it [here](https://github.com/VilnaCRM-Org/user-service/blob/main/config/packages/security.yaml). 

The length of Password Hashing is configurable via the `.env` file, with the `PASSWORD_HASHING_COST` value, which currently equals 16.

#### Confirmation Tokens 

Confirmation Tokens are used to confirm the user's email. In User Service, they are represented by hexadecimal strings, and stored in Redis for a limited time. 

You can find our config for it [here](https://github.com/VilnaCRM-Org/user-service/blob/main/config/packages/cache.yaml). 

The length of Confirmation Tokens is configurable via the `.env` file, with the `CONFIRMATION_TOKEN_LENGTH` value, which currently equals 10.

Learn more about [[Security Documentation|Security-Documentation]]