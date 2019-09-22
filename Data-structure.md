Data is synchronized to Google Cloud Platform only and only if:
- Host user has created inputs
- Has logged-in using his Google account
- And has invited a trusted third party to visualize or edit the data

Otherwise, data will remain on the smartphone

# Cloud hosting

Data is stored by using [Realtime Database](https://firebase.google.com/docs/database) from Firebase

# Data structure

Everything is stored under the path ```/users/{generated_uuid}```

For a standard user, which is the proprietary of the data, it looks like this:
```json
{
  "inputs" : {
    "1568370627" : {
      "bottle" : 170,
      "date" : 1568370627,
      "day" : 1568325600,
      "timers" : {
        "left" : 0,
        "right" : 0
      },
      "vitaminD" : true
    },
    "1568373224" : {
      "bottle" : 0,
      "date" : 1568373224,
      "day" : 1568325600,
      "timers" : {
        "left" : 724000,
        "right" : 0
      },
      "vitaminD" : false
    }
  },
  "invites" : [
    {
      "email" : "b*******@gmail.com",
      "status" : "active",
      "uid" : "tejqOuE6MWNemCrVWFZ0epkPGX93"
    }
  ]
}
 ```

where ```inputs``` is a big dataSet (converted back into an Array in the native App). Every key in this object is the unix timestamp when one has submitted the inputs. The values contains relevant fields used displayed on screen. Dates are stored using timestamps, breastfeeding sessions are stored in milliseconds, and bottles in mL.

If this user has invited a trusted party, and this person has entered the right code, his data will look like this:
 ```json
{
  "linked" : "YfqWa9MtCpMCG1dKZkZfLadrINP2",
}
 ```

It might have a key  ```inputs``` if he has previously entered some data, but it won't be used once his account will be linked.
