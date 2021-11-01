This folder includes 10 policy-based multi-agent reinforcement learning algorithms.

`CLASS models.coma.COMA(args, target_net=None)`

`CLASS models.facmaddpg.FACMADDPG(args, target_net=None)`

`CLASS models.iac.IAC(args, target_net=None)`

`CLASS models.iddpg.IDDPG(args, target_net=None)`

`CLASS models.ippo.IPPO(args, target_net=None)`

`CLASS models.maac.MAAC(args, target_net=None)`

`CLASS models.maddpg.MADDPG(args, target_net=None)`

`CLASS models.mappo.MAPPO(args, target_net=None)`

`CLASS models.matd3.MATD3(args, target_net=None)`

`CLASS models.sqddpg.SQDDPG(args, target_net=None)`

If `target_net=None`, the model would not instantiate a target network. Otherwise, a target network would be instantiated.

### wwww
If you would add a new implementation of multi-agent models, you should implement a class inheriting `CLASS model.Model(args)`. Specifically, you **must** implement the following functions.

`def construct_value_net(self)`

`def get_loss(self)`

`def get_actions(self)`

`def value(self, obs, act, last_act=None, last_hid=None)`

`def construct_model(self)`
