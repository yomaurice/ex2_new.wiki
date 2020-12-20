# general page:
as explained in the readme file our coding was based on some  main functions and algorithms in this page I will list themand give a very short explanation and then every page will go in to further detail about each one.
we will first start with the login page.
the login page was done by using the javafx technology.
the next function we will talk about is the original placing of the agents.
the agents get placed at the beginning of the level on the nodes closest to the highest ranking Pokémon and get assigned to that Pokémon. 
once the game starts, they eat the Pokémon they were assigned to, and then calculate the next most worthy Pokémon to catch.
their is of course a separate wiki page for calculating the highest ranking Pokémon.
once all agents are assigned to the next Pokémon (can definitely be the same Pokémon that was just caught) they calculate the fastest way to it - and start running towards it.
the  calculation of the fastest (most efficient) way to the Pokémon uses the shortest path method which uses the Dijkstra algorithm. details of the calculation and the methods it uses will be brought on different wiki pages.

this process in the game goes on until the time runs out, and is correct for numerous agents simultaneously.
we will then bring a nother page that will explain the different problems we had and how we overcame them.