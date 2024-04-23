# User Guide

Welcome to the User Guide for User Service. This guide aims to provide you with all the necessary information to use our service and its features.

## Setting up OAuth Server

We utilize OAuth to handle the authentication and authorization of users, and for it to function properly, you have to register an OAuth client in User Service.

To do it, navigate to the project's root directory and run this sequence of commands:

```bash
make sh
bin/console league:oauth2-server:create-client <name>
```

You'll receive Client Identifier and Client Secret, which will be used for further authentication and authorization.

Check [this link](https://github.com/thephpleague/oauth2-server-bundle/blob/master/docs/basic-setup.md) for more info about OAuth client configuration.

## Grants

Once you've set up the OAuth server, and registered a Client, you can use redeemed credentials authentication and authorization.

Here is the list of grants User Service supports:
1. **Authorization Code:** Flow where a client application obtains an authorization code from the authorization server, which is then exchanged for an access token to access protected resources. Learn more [here](https://oauth2.thephpleague.com/authorization-server/auth-code-grant/).
2. **Client Credentials:** Flow involves a client application directly exchanging its credentials for an access token.  Learn more [here](https://oauth2.thephpleague.com/authorization-server/client-credentials-grant/).
3. **Password:** Flow involves a user's credentials being sent to the authorization server for authentication, resulting in the issuance of an access token directly to the client application.  Learn more [here](https://oauth2.thephpleague.com/authorization-server/resource-owner-password-credentials-grant/).

## How to use Access Tokens

Once you've obtained an Access Token using one of the Grants mentioned above, you can use it to access protected resources. 

```bash
curl -H "Authorization: Bearer YOUR_ACCESS_TOKEN" https://api.example.com/data
```

Learn more about OAuth and other endpoints in [[API Endpoints|API-Endpoints]]