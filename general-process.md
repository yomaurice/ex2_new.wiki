as a first step we got everything to run, without caring about amount of move command used.
we then tried cutting down by placing the agents at the correct place.
we then had a problem that the agents would get stuck at a specific node.
we solved that by ..
later we had a problem that an agent would calculate the shortest path to the Pokémon, then it would go one node, and when it would next calculate it would  think the shortest path was back from where it came from and would end up getting stuck going back and forth between to nodes.
we solved this problem by calculating the shortest path at a lower frequency.
we managed to get a higher score by tracking the most valuable Pokémon. we did this by creating a list of the shortest distance and value of each Pokémon.
  

   