Welcome to the PostDataToBot wiki!

- Firstly this is the Echo bot with the ability to send data to http://localhost:3979/api/Sample 
- Set a break point in Controller/SampleController PostAsync method and then use PostMan to Post this JSON string {"testString":"test"} http://localhost:3979/api/Sample
- You should now see test appear in the SampleString object
