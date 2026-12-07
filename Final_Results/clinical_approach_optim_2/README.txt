This is by far the most important directory of the entire repository.

The axisymmetric_clinical_optim_2.mph file contains every implementation of the workflow I developed, most importantly, the working temperature-controlled feedback loop. You can copy the acoustic and bioheat module setup (at your discretion) from here, and I strongly encourage you to use this model to learn how to set things up.

The figures are both generated with the same model, though 'cooling_figures' contains the results exclusively when the transducer state has turned off (see the model for more details).

DO NOT RE-RUN THE MODEL, as it will take a very long time to run and all the stored data (20 GB) will be lost if this process is cancelled.