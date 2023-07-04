Term: Discount Factor

Official Definition: 
A hyperparameter tuned by the user which represents how much future events lose their value according to how far away in time they are.

Paraphrased Definition: 
We typically weigh future rewards lower than we weigh immediate rewards.

Formulas involved and their meanings: 
If Gamma is equal to 0, you only care about immediate reward (agent is acting myopically; not thinking of future and what may happen later on)
If Gamma is equal to 1, your future rewards are exactly as beneficial to you as your immediate rewards

Question: 
Does the discount factor of Gamma always have to progress in a geometric fashion? If so why?

Source/Citation: 
“Stanford CS234: Reinforcement Learning | Winter 2019 | Lecture 2 - given a Model of the World.” YouTube, 29 Mar. 2019, www.youtube.com/watch?v=E3f2Camj0Is&amp;list=PLoROMvodv4rOSOPzutgyCTapiGlY2Nd8u&amp;index=2. 