Using a robot "brain" (which often refers to a machine learning model) for a game can be an excellent and educational idea, but it depends heavily on your goals and experience level
. The easiest approach for a beginner is to use a simulation within a standard game engine, not to create a brand-new engine from scratch. 
Is it a good idea for learning?
Yes, creating a game with AI is a fantastic learning project for understanding how AI and robotics work.

    Practical application: Building a game is a more accessible way to see an AI model in action compared to building a physical robot.
    Intuitive feedback: In a game simulation, you get instant visual feedback on how your AI is performing, which makes debugging and fine-tuning the model much more intuitive than with a physical robot.
    Focus on AI: It allows you to concentrate solely on the AI's logic without the added complexity of hardware, power management, and physical construction. 

Is it a good idea for making a sellable game?
No, it is likely not a good idea for a commercial game unless you are an expert programmer.

    Game engine complexity: Building a game engine from the ground up is an incredibly difficult undertaking, even for experienced developers. A modern game engine like Unity or Unreal contains vast, complex systems for rendering, physics, audio, and more, which are not related to AI.
    Existing alternatives: For developing a game, you should use an existing game engine. These engines already have robust tools for integrating AI and machine learning.
    Focus on the game: Your primary goal in game development should be to create engaging gameplay, not to build the underlying engine. Using off-the-shelf tools lets you focus on creating the content, story, and mechanics that make a game fun. 

The best path for a beginner: Simulating in a standard game engine
Instead of building a "game engine," you should use a standard game development platform that is designed to handle this kind of project.
Recommended platforms

    Unity: A top choice for beginners, Unity offers a machine learning toolkit called Unity ML-Agents. It is specifically designed to let you train intelligent agents (your "brain") using reinforcement learning within the Unity environment.
    Godot: A free and open-source game engine that is also excellent for learning. While it lacks a dedicated ML-Agents tool, its open-source nature and Python integration make it a great choice for implementing AI concepts from scratch. 

Your project plan

    Choose a platform: Start with Unity and the ML-Agents toolkit.
    Create a virtual environment: Design a simple game world, like a maze or a track, for your robot to learn in.
    Define a reward system: Program the game to give your AI a "reward" when it does something good (e.g., reaching a checkpoint) and a "penalty" when it does something bad (e.g., hitting a wall).
    Create the AI brain: Implement a reinforcement learning algorithm (like Q-learning, as mentioned before) using the Unity ML-Agents framework.
    Train the robot: Run the simulation thousands of times. The AI will learn through trial and error, making better decisions over time to maximize its rewards.
    Transfer the learning: Once the AI has learned the optimal strategy in the simulated environment, you can export the trained model. This can then be integrated into your actual robot's code, so it can apply what it has learned in the real world. 