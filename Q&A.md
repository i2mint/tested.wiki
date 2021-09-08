

# How should I specify the `model_action`? 

First, know that if you don't specify it, a default one will be chosen for you. 

But if that default choice is not what you need, know that the form it should have is:

```
(learner, X) -> learner_output
```

If the function you want to call is a learner method, you could always say

```
type(learner).the_method
```

which is a `(learner, X)` function -- as opposed to `learner.the_method` which is a function on `X` only. 

The `learner_equivalence` main function has been setup for future "Postelization" -- i.e. to make it convenient/flexible for a user to express this `model_action`. 

![image](https://user-images.githubusercontent.com/1906276/132597371-f5407d67-f9df-4813-a5d0-36409693927f.png)

At the time of writing this, `get_model_action_and_equivalence_scorer` function is:

![image](https://user-images.githubusercontent.com/1906276/132597200-17f44084-5dc6-4f23-8273-8cef7677df43.png)

This function is meant to be the place where we can extend the ways a user can express this model action. For example, we could say that if the user specifies a string, then he means getattr(mod, that_string) etc.


