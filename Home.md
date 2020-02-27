Welcome to the Anagrams wiki!

# Prerequisites
1. Maven
2. Java 1.8

# Build and execution steps
```
git clone https://github.com/imran1708/Anagrams.git 
cd Anagrams/
```

## [I] For comparing 2 strings to check anagram
```
cd codingchallenge
mvn clean install 
cd target
java -jar codingchallenge-0.0.1-SNAPSHOT.jar
```

## [II] For Anagram REST API and compute all possible Anagrams
```
cd anagram-rest-ws
mvn clean install 
cd target
java -jar anagram-rest-ws-0.0.1-SNAPSHOT.jar
```

# Note regarding unit tests

Unit tests for both [I] and [II] will be run when jars are built. However if they need to be run separately, then please follow the steps below:

## To run unit tests for comparing 2 strings for checking anagrams
```
cd codingchallenge
mvn clean test
```

## To run unit tests for Anagram REST API and computing all possible Anagrams
```
cd anagram-rest-ws
mvn clean test
```