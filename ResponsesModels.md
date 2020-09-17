- [Jwt Response](#jwt-response)
- [User Response](#user-response)
- [Interaction Event](#interaction-event)
---
# Responses




## Jwt response

**Example**
```yaml
{
    "token": "sydhaget",
    "date": 2020-12-21,
    "user": Object - UserResponse
}
```
[UserResponse](#user-response)






---
## User response

**Example**

```yaml
{
    "username": "kuba",
    "email": "tline@admin.site",
    "fullName": "Jakub Adamski",
    "creationTime": 2020-01-23,
    "followers": List of InteractionEvent,
    "roles": [
        "ROLE_ADMIN",
        "ROLE_USER"
    ],
    "likes": [
        "kubatl",
        "tline",
    ],
    "subscriptionEnd": "2020-01-21", #string
    "subscriptionID": "deffrgrg", #Stripe ID
    "card": "visa4242",
    "blocked": true,
    "profileViewsNumber": 45 #Long
}
```
[Interaction Event](#interaction-event)


---
# Models






## Interaction event

**Example**

```yaml
{
    "date": 2020-12-31,
    "follow": "kuba",
    "like": null, #string
    "timelineId": null, #string
    "deviceId": "Chrome Android"
}
```