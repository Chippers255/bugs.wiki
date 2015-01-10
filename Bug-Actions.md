All bugs are capable of making different actions, at the beginning of the project the bugs actions will be pre-programmed. Eventually I wish to create a reinforcement learning system so the bugs can make their own decisions for their actions.

## Movement
The bugs need to move. They will be able to make one move per time tick based on their hunger levels and size related speed. The decision of which direction to be moved will be evolved using a neural neural network trained with a genetic algorithm. A bugs immediate surroundings and closest food source will be made available as inputs. The output of the movement part of the brain will be one of eight directions to move. I may choose to restrict this to four directions for speed reasons in training.

## Perception
The bugs will have perception of the immediate eight squares surrounding them. They will be able to distinguish food types, obstacles, other bugs and their details. Bugs will also know their relative direction to their closest food source.

## Mating
Bugs will need to procreate in order for the evolutionary learning to work. Bugs will be able to mate with other bugs that have a different gender and colour. Bugs will be capable of creating multiple offspring if their genes allow it. Initially bugs will be forced to mate if they encounter a compatible mate. Later on I hope to implement the ability for each mate to agree.

## Attacking
Bugs will be capable of attacking one another. Large bugs do more damage and smaller bugs do less. In the beginning bugs will only fight different coloured bugs but through reinforcement and evolutionary learning later on they should be able to decided who and when to attack.