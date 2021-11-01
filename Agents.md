This folder includes 4 sorts of agent policies.

`CLASS mlp_agent.MLPAgent(input_shape, args)` is the policy of MLPs with learned mean of a continuous action only.

`CLASS mlp_agent_gaussian.MLPAgent(input_shape, args)` is the policy of MLPs with learned mean and log\_std of a continuous action. 

`CLASS rnn_agent.RNNAgent(input_shape, args)` is the policy of GRUs with learned mean of a continuous action only.

`CLASS rnn_agent_gaussian.RNNAgent(input_shape, args)` is the policy of GRUs with learned mean and log\_std of a continuous action.