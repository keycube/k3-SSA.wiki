# General recommandations from "Pitfalls of Shoulder Surfing Studies"
> https://doi.org/10.14722/usec.2015.23007

## Limitations regarding our study

Most research papers, this one included, usually treat the efficiency of a new authentication method in regard to SSA by having participants trying to "spy" on the researcher, who is usually typing or recorded doing so and played back to the participant.  
However, in our experiment, roles will be inverted. Participants will type on a computer keyboard, or a phone keyboard, or a keycube. This difference may be explained by the fact that we want to analyze a new keyboard model and not specifically what is happening while someone is logging in an app for instance.  
This means that certain points in the below recommandations might not be relevant in our study.  
**This must be taken into account.**

# Recommandations

1. Input errors should be measured. This would give us information that could be misleading during our analyses.
2. Notice how participants interact with the specified scheme as we could uncover side-channels. In our case, it could mean that we should check how participants are typing and positioned because it could give us data on how they would be typing in real life.
3. Randomness and side-channels interactions should be limited, because it would induce biases and imprecision during the analysis.
4. Core defenses should be isolated ; if we type on a privacy screen and have a scrambled keyboard, we wouldn't know what reinforced our security and to what extent.
5. No distracting parts should be in the experiment, training is advised. Here, they mean that experimented people on the keycube should be preferred. They also mean that the scenario should be as simple as possible (see revised version of methodology).
6. Researchers should allow participants a number of observations that matches their assumptions about the scenario and the environment where the scheme will be deployed. Those should be documented.
7. Live observations must be preferred. Video analysis would not reflect the in-real life conditions (angles, pauses, replay...).
8. An expert on each device should be observing the input (difficult in our case, will be ourselves anyways if we do not give people recordings to do so themselves).
9. Observation strategies should be taken into account and documented (do we see fingers going multiple times on a specific key, watch a hand and then the other...).