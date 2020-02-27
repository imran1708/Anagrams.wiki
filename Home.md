Welcome to the Anagrams wiki!

# Prerequisites
1. Maven
2. Java 1.8

# Build and execution steps
```
git clone https://github.com/imran1708/Anagrams.git 
cd Anagrams/
```

## I] For comparing 2 strings to check anagram
```
cd codingchallenge
mvn clean install 
cd target
java -jar codingchallenge-0.0.1-SNAPSHOT.jar
```

## II] For Anagram REST API and compute all possible Anagrams
```
cd anagram-rest-ws
mvn clean install 
cd target
java -jar anagram-rest-ws-0.0.1-SNAPSHOT.jar
```