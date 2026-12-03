# SuperFinalFuse

The FYP_2 Jenkins job polls main every two minutes. A new revision runs five
checkpoint notification PlayMode tests before building the Windows x64 player
with Unity 6000.0.79f1. Each successful run archives a ZIP containing the player
and build-info.json. Match its commit and buildNumber to the Jenkins run.
Keep the Jenkins workspace separate from the interactive Unity editor.
