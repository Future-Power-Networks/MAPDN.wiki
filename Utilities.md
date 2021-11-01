# Replay Buffer

The `replay_buffer.py` provides 2 sorts of replay buffers as follows.

`class TransReplayBuffer(size)` is the replay buffer that stores the transition snippet such as $(s\_{t}, a\_{t}, r\_{t}, s\_{t+1})$. `size` is for the replay buffer size.

`class EpisodeReplayBuffer(size)` is the replay buffer that stores the complete episode such as $(s\_{0}, a\_{0}, r\_{0}, s\_{1}, s\_{1}, a\_{1}, r\_{1}, s\_{2}, ..., s\_{T})$. `size` is for the replay buffer size.

# Tester

The `tester.py` provides `class PGTester(args, behaviour_net, env, render=False)` that is a driver for testing the trained algorithms. If you would know how to use this class, please see `test.py` for details.

# Trainer
 
The `trainer.py` provides `class PGTrainer(args, model, env, logger)` that is a driver for training algorithms. If you would know how to use this class, please see `train.py` for details.