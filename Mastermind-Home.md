Welcome to the mastermind wiki!
Test api:

1. Launch mastermind api with docker-compose:
`docker-compose up -d`
This command launch mastermind-api and mongo data base
2. Test the api:
 
   Create new game with: `http://localhost:8080/game`
 
   With game id, you can play with following endpoint: `http://localhost:8080/game/check`
 
   If you have four RED flags you win
3. If you are codemaker, you'll can see game info in:
   `http://localhost:8080/game/{id}`
4. See all unresolved games
   `http://localhost:8080/game/`
5. See history of specific game
   `http://localhost:8080/game/history/{game}`
    