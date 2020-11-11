So far this is more or less just a dev service for learning and using events within this app.

# Eventbased
It triggers when the "stats" from the character services change and can block(reserve) the character in use for a certain time. This gets done by triggering the expiration service.

# Use Case
The idea would be to make it possible for multiple users to change the character. For example if the dm wants to update the invetory or HP or EXP.

Therefore the blocking would be necessary so that just users that triggerd the change can edit the stats at the same time.