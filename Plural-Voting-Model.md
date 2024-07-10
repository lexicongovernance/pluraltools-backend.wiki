In this section, we introduce the **plural voting model**, which uses a mechanism known as **connection-oriented cluster match** to enhance the vote's resistance to collusion. This means that groups of people cannot unfairly work together to manipulate the vote. The following description of the model is based on [1].

### The Model 

The idea of the model is to take into account pre-existing relationships among agents in different groups. Imagine you have two groups, let's call them `x` and `y`. Instead of simple adding up votes from each group, pre-existing relationships between agents in each group are taken into account to discount votes depending on the intensity of relationships. For example, if an agent from group `x` is connected to an agent in group `y` in some way (like being friends, work affiliates, or having some shared interests), their contribution is **attenuated (discounted)**. This attenuation is calculated using the following function: 

$$
\large{
K_{p}(i,h) = \begin{cases}
\sqrt{c_{i,p}} & \quad \text{if } i \in h \text{ or } &exist;j \in h \text{ such that } |T_i &cap; T_j| \geq 1 \\
c_{i,p} & \quad \text{otherwise }
\end{cases}
}
$$

$K_{p}(i,h)$ denotes how much to discount a agent's contribution to project $p$ based on their connections to the other group, where the number of votes of agent $i \in N$ is denoted by $c_i$. Furthermore, $T_i$ counts the number of groups of agent $i$. The first condition says that the number of votes of agent $i$ gets square rooted if agent $i$ is part of the group $h$ itself or if some member of $h$ has a relationship with agent $i$ through some other group.
 
The entire formula of the **plural voting model** that uses **connection-oriented cluster match** can be denoted as follows:

$$
\large{
score_{p} = \sqrt{\sum\limits_{\substack{i \in N}} c_{i, p} + \sum\limits_{\substack{g \in G}}\sum\limits_{\substack{h &ne; g}}\sqrt{\sum\limits_{\substack{i \in g}}\frac{K(i,h)}{|T_i|}}\sqrt{\sum\limits_{\substack{j \in h}}\frac{K(j,g)}{|T_j|}}}
}
$$

The formula consists of two parts. The first part adds up the number of votes of each agent for project $p$. The second term calculates the interactions between pairs of groups, but with votes discounted based on pre-existing agent relationships. Therefore, its harder to collude for agents with known pre-existing relationships. 

**Only one group per agent:** 

In the case when each agent can only be part in one group, for example because the implementer of the underlying vote enforces it, the model simplifies to the following:

$$
\large{
score_{p} = \sqrt{\sum\limits_{\substack{i \in N}} c_{i, p} + \sum\limits_{\substack{g \in G}}\sum\limits_{\substack{h &ne; g}}\sqrt{\sum\limits_{\substack{i \in g}}v_{i,p}}\sqrt{\sum\limits_{\substack{j \in h}}v_{j,p}}}
}
$$

Essentially, the **K(i,h)** becomes irrelevant when agents cannot be in muultiple groups at a time, as there are no inter-group relationships. In this scenario, the calculations are influenced solely by the relationships defined by agents who are in the same group.


### Example 

Consider the following example that illustrates the mechanics of the model. There are three agents who all give $4$ votes each to a given project. As a baseline lets calculate the score under **quadratic voting** which is simply the sum of the square root of the votes of each agent (I.e. `6`). However, under **plural voting** relationships between agents are taken into account. Lets assume the three agents are part of the following two groups

- group_0: [agent_0, agent_1]
- group_1: [agent_1, agent_2] 

As one can see `agent_1` is in `group_0` and in `group_1`. Given this information the first term of the **connection-oriented cluster match** formula gets calculated as follows. The first double sum requires to sum votes over each group and for each agent within that group. The first agent of `group_0` is `agent 0` who gives $c_0 = 4$ votes and is part of $T_0 = 1$ group. Therefore, $c_0/T_0 = 4$. The second agent (`agent_1`) vote $c_1 = 4$ but is part of two groups $T_1 = 2$. Therefore, $c_1/T_1 = 2$. Now one has to go back to the first sum and do the same calculation for `group_1`. As a result the first term equates to **12**. Here an overview of all terms to check the calculation: 

`{'group_0': {'agent_0': {'votes': 4, 'num_groups': 1, 'votes/num_groups': 4.0}, 'agent_1': {'votes': 4, 'num_groups': 2, 'votes/num_groups': 2.0}}, 'group_1': {'agent_1': {'votes': 4, 'num_groups': 2, 'votes/num_groups': 2.0}, 'agent_2': {'votes': 4, 'num_groups': 1, 'votes/num_groups': 4.0}}}`

For the second term, we need to sum over all pairs of groups that are not equal to each other. Here it might be good to first look at the result and then look at the individual terms afterwards: 

**First Sum:**
`{'group_0': {'group_1': {'interaction_term1': {'agent_0': {'vote_attenuation': 2.0, 'num_groups': 1, 'vote_attenuation/num_groups': 2.0}, 'agent_1': {'vote_attenuation': 2.0, 'num_groups': 2, 'vote_attenuation/num_groups': 1.0}}, 'interaction_term2': {'agent_1': {'vote_attenuation': 2.0, 'num_groups': 2, 'vote_attenuation/num_groups': 1.0}, 'agent_2': {'vote_attenuation': 2.0, 'num_groups': 1, 'vote_attenuation/num_groups': 2.0}}, 'sum_attenuated_votes_term1': 3.0, 'sqrt_sum_attenuated_votes_term1': 1.7320508075688772, 'sum_attenuated_votes_term2': 3.0, 'sqrt_sum_attenuated_votes_term2': 1.7320508075688772, 'multiplied_interaction_terms': 2.9999999999999996}},` 

First, we must sum over each group and for each group over all other groups. In this example this is straight forward as, for example, the only other group than `group_0` is `group_1`. So lets start with `group_0` where the other group is `group_1`. For each agent within `group_0` we must calculate $K(i,1)/T_i$. For both agents in `group_0` the number of votes gets square rooted. For `agent_0` the contribution gets square rooted becuase `agent_0` has a releationship with `agent_1` who is part of `group_1`. For `agent_1` the contribution gets attenuated because `agent_1` is part of `group_1` herself. The same calculation must be done for the second interaction term from the perspective of each agent in `group_1`. The last step is to sum the attenuated votes for each interaction term, square roote them individualy, and then multiply them. The result is **2.9999999999999996**. Now we can go back to the beginning of the formula and do the calculation for `group_1` (i.e. the second and last element of $G$):     

**Second Sum:**
`'group_1': {'group_0': {'interaction_term1': {'agent_1': {'vote_attenuation': 2.0, 'num_groups': 2, 'vote_attenuation/num_groups': 1.0}, 'agent_2': {'vote_attenuation': 2.0, 'num_groups': 1, 'vote_attenuation/num_groups': 2.0}}, 'interaction_term2': {'agent_0': {'vote_attenuation': 2.0, 'num_groups': 1, 'vote_attenuation/num_groups': 2.0}, 'agent_1': {'vote_attenuation': 2.0, 'num_groups': 2, 'vote_attenuation/num_groups': 1.0}}, 'sum_attenuated_votes_term1': 3.0, 'sqrt_sum_attenuated_votes_term1': 1.7320508075688772, 'sum_attenuated_votes_term2': 3.0, 'sqrt_sum_attenuated_votes_term2': 1.7320508075688772, 'multiplied_interaction_terms': 2.9999999999999996}}}`

**Adding terms and taking the square root:**

Now we need to add the terms that we calculated. The first term of the formula **12** plus the second term **5.99 (2.999 + 2.999)** which equates to **17.99**. The last step is to take the square root of the terms to get the final plurality score of **4.24**. Note that the plurality score is lower than the score under quadratic voting due to the fact that connection oriented cluster match discounts contributions given the intensity of relationships between agents.

### References 
[1] [Miller, J., Weyl, E. G., & Erichsen, L. (2022). Beyond Collusion Resistance: Leveraging Social Information for Plural Funding and Voting. Available at SSRN 4311507.](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4311507)

