# File description
Contains the abstract Environment and Agent classes, as well as the HanabiEnv class.

# HanabiEnv class
This class is the reinforcement learning interface to DeepMind's Hanabi environment.

## Usage
    environment = rl_env.make()  
    config = { 'players': 5 }  
    observation = environment.reset(config)  
    while not done:  
        # Agent takes action  
        action =  ...  
        # Environment take a step  
        observation, reward, done, info = environment.step(action)  