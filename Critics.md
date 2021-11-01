This folder includes 4 sorts of critics.

`CLASS maac_critic.AttentionCritic(args)` is the critic especially for MACC.

`CLASS mlp_critic.MLPCritic(input_shape, output_shape, args)` is the critic that is modelled as MLPs.

`CLASS qmix.QMixer(args)` is the critic that is shaped as QMixer that is especially for FacMADDPG.

`CLASS rnn_critic.RNNCritic(input_shape, output_shape, args)` is the critic that is modelled as GRUs.