SUPPLEMENTARY PRETRAINED MODELS

Associated manuscript:
Track-Primitive Recombination and Performance-Gated Curriculum Learning for
Zero-Shot Generalization and Track-Specific Transfer in Autonomous Racing

1. CONTENTS AND PURPOSE

This package provides the pretrained general driving policy and seven
track-specific specialist policies described in the associated manuscript.
It contains model checkpoints and the metadata needed to load them for
frozen-policy evaluation in DeepRacer-for-Cloud using MinIO storage.

The model files occupy approximately 372.6 MiB after extraction. Additional
disk space is needed for the separately installed simulation environment and
for newly generated evaluation outputs.

Extracted directory structure:

  README.txt
  general_policy/model/
  specialist_2018/model/
  specialist_2019/model/
  specialist_2020/model/
  specialist_2021/model/
  specialist_2022/model/
  specialist_2023/model/
  specialist_2024/model/

Each model/ directory contains seven files:

  .coach_checkpoint
  .ready
  <checkpoint>.data-00000-of-00001
  <checkpoint>.index
  <checkpoint>.meta
  deepracer_checkpoints.json
  model_metadata.json

Retain all seven files and their original filenames, including the
dot-prefixed files. Keep each model_metadata.json with its corresponding
weights.

2. REQUIRED SOFTWARE AND REFERENCE LOADING ENVIRONMENT

These instructions assume an existing, working DeepRacer-for-Cloud
deployment with Docker and a configured MinIO bucket. The reference loading
test used an Ubuntu 20.04.1 LTS host and the simulation image:

  awsdeepracercommunity/deepracer-simapp:6.0.2-cpu

Install and configure the environment separately using the community
deployment documentation:

  https://aws-deepracer-community.github.io/deepracer-for-cloud/

Environment-variable reference:

  https://aws-deepracer-community.github.io/deepracer-for-cloud/reference.html

3. MODEL SELECTION

Model directory     Supplied checkpoint
general_policy      125_Step-19387.ckpt
specialist_2018     163_Step-21725.ckpt
specialist_2019     175_Step-37020.ckpt
specialist_2020     164_Step-32689.ckpt
specialist_2021     186_Step-77648.ckpt
specialist_2022     219_Step-81331.ckpt
specialist_2023     327_Step-241859.ckpt
specialist_2024     586_Step-930310.ckpt

Each directory contains one checkpoint. Use DR_EVAL_CHECKPOINT=best for
all eight models.

Specialist target tracks and simulator identifiers:

Model directory     Target track                    DR_WORLD_NAME
specialist_2018     re:Invent 2018                  reinvent_base
specialist_2019     Smile Speedway                 reInvent2019_track
specialist_2020     American Hills Speedway        Austin
specialist_2021     European Seaside Circuit       Monaco
specialist_2022     RL Speedway                    2022_summit_speedway
specialist_2023     Fumiaki Loop                   FS_June2020
specialist_2024     Vivalas Speedway               caecer_gp

Preserve the capitalization of simulator identifiers. For the general
policy, choose a track in the manuscript's evaluation set; LGSWide is used
as the example below. The same general-policy checkpoint is retained when
switching evaluation tracks.

4. IMPORT INTO MINIO

Extract Supplementary_Models.zip before uploading. Upload the eight model
directories to the root of the MinIO bucket configured for your deployment.
The example bucket name is bucket. The resulting object paths must be:

  bucket/general_policy/model/<model files>
  bucket/specialist_2018/model/<model files>
  bucket/specialist_2019/model/<model files>
  bucket/specialist_2020/model/<model files>
  bucket/specialist_2021/model/<model files>
  bucket/specialist_2022/model/<model files>
  bucket/specialist_2023/model/<model files>
  bucket/specialist_2024/model/<model files>

For example, the 2018 checkpoint index must be at:

  bucket/specialist_2018/model/163_Step-21725.ckpt.index

Include .coach_checkpoint and .ready when uploading. Do not add an extra
Supplementary_Models/ directory between the bucket and the model names.
Uploading the ZIP as one object does not extract or import its contents.
README.txt can remain outside MinIO; it is not read by the evaluator.

5. CONFIGURE EVALUATION

On the evaluation server, open the existing configuration:

  cd ~/deepracer-for-cloud
  nano run.env

If DeepRacer-for-Cloud is installed elsewhere, use that installation path.
Edit the existing variable entries rather than adding duplicate entries.

For the 2018 specialist example, set:

  DR_RUN_ID=0
  DR_LOCAL_S3_BUCKET=bucket
  DR_LOCAL_S3_MODEL_PREFIX=specialist_2018
  DR_WORLD_NAME=reinvent_base
  DR_RACE_TYPE=TIME_TRIAL
  DR_CAR_BODY_SHELL_TYPE=deepracer
  DR_EVAL_CHECKPOINT=best
  DR_EVAL_NUMBER_OF_TRIALS=10
  DR_EVAL_IS_CONTINUOUS=False
  DR_EVAL_MAX_RESETS=100
  DR_EVAL_OFF_TRACK_PENALTY=2.0
  DR_EVAL_RESET_BEHIND_DIST=1.0
  DR_EVAL_REVERSE_DIRECTION=False
  DR_ENABLE_DOMAIN_RANDOMIZATION=False
  DR_EVAL_SAVE_MP4=False

Retain the deployment's existing MinIO endpoint, credentials, and other
environment settings. The saved reference evaluation configurations use
a collision penalty of 5.0 seconds; retain that value. Check the generated
evaluation configuration or startup log if a setting is in doubt.

DR_LOCAL_S3_MODEL_PREFIX is the model directory name only. It excludes
the bucket name and the trailing /model component. For example, use
specialist_2018, not bucket/specialist_2018/model.

For the general-policy example, replace these two lines:

  DR_LOCAL_S3_MODEL_PREFIX=general_policy
  DR_WORLD_NAME=LGSWide

For another specialist, set its model directory and DR_WORLD_NAME according
to Section 3.
DR_EVAL_CHECKPOINT remains best for every model in this package.

6. START AND CHECK THE EVALUATION

Save run.env. In a Bash terminal on the server, run:

  cd ~/deepracer-for-cloud
  source bin/activate.sh
  dr-start-evaluation

For the 2018 example, confirm that the startup log reports:

  Evaluation of model s3://bucket/specialist_2018 starting.

It should download:

  specialist_2018/model/model_metadata.json

and report restoration of:

  ./checkpoint/agent/163_Step-21725.ckpt

The agent should then enter the evaluation phase. For another model,
check its prefix and checkpoint against Section 3. Confirm that WORLD_NAME
matches the intended evaluation track.

Allow the evaluation to finish. Before switching to another model or
track, stop any remaining evaluation service with dr-stop-evaluation.
Edit run.env, reload the environment with source bin/activate.sh, and
start the next evaluation.

7. OUTPUTS AND RESULT INTERPRETATION

The reference deployment writes trajectory outputs under a timestamped
prefix in the selected MinIO model directory:

  bucket/<model directory>/evaluation-<timestamp>/

Look inside the generated evaluation-simtrace directory for the trajectory
CSV, such as 0-iteration.csv. The startup log reports the actual output
locations.

Separate single-lap trials using the CSV episode column. A clean lap must
finish the lap and contain no off_track, crashed, or reversed events in
episode_status. A lap_complete record or 100% progress alone is not
sufficient: a trial may finish after a fault and reset. Pause records are
not additional fault events.

For a clean lap, compute elapsed simulation time as the lap-completion
tstamp minus the first recorded tstamp of that episode. The best clean-lap
time is the minimum over clean laps only. If no clean lap is observed,
report no best clean-lap time for that evaluation group.

For general-policy strict evaluation, apply the manuscript's evaluation
lap, evaluation group, and evaluation set criteria. All 10 trials in one
same-track group must be clean for that group to pass; do not combine
successful laps from different groups. Keep each evaluation round separate
when computing coverage across the 34 tracks. Refer to the manuscript for
the complete evaluation and retest protocol.

These instructions describe loading and evaluation. Compute each new
evaluation's results from its generated logs and keep model parameters
frozen throughout the evaluation.

