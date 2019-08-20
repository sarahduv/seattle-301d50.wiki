# Steps & Code to Setup a Basic Server

* Run npm init -y - the y will auto fill the questions with a yes
* Run npm install -S express dotenv - the -S will save express and dotenv
* node server.js or nodemon will start your server
* ctrl + c will close the server
* It is typical to have your server be on port 3000
* If you get a cors error --> npm install -S cors
* Wrap all of your coe in a try catch block

## The code setup for the basic server is below:

'use strict';

const express = require('express');

const cors = require.('cors');

require('dotenv').config()

const app = express();

app.use(cors);

const PORT = process.env.PORT;

app.get('/location', (request, response) => {
  try {
//   const x = {
//     "search_query": "seattle",
//     "formatted_query": "Seattle, WA, USA",
//     "latitude": "47.606210",
//     "longitude": "-122.332071"
//   }

  const geoData = require('./data/geo.json');
  // the search query comes from the front end
  const searchQuery = request.query.data;

  // the other 3 below come from geo data

  const formattedQuery = geoData.results[0].formatted_address;
  const lat = geoData.results[0].geometry.lat;
  const long = geoData.results[0].geometry.lng;

  const formattedData = {
        // search query comes from the front end
        search_query: searchQuery,
        formatted_query: formattedQuery,
        latitude: lat,
        longitude: long
      }
    response.send.(formattedData);

    } catch(error){
    console.error(error);
    response.send(error.message);
  }
})

app.listen(PORT, () => {console.log(`app is up on PORT ${PORT}`)});
