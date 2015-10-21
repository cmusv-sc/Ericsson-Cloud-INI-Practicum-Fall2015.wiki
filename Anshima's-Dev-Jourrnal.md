**Sprint 4:**
To connect to mongodb set the environment variable

docker run --name movies --link some-mongo:mongo -d -p 9090:9090 -e SPRING_DATA_MONGODB_URI=mongodb://52.91.195.64/userregistration  anshima/movie-service