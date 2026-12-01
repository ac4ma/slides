# Data of the slides of exercise 4

Produced with the solution of exercise 4 (Geant4 11.4.3, course image), so that the notebook runs
without Geant4:

- `fine_{nominal,nist,copy}.npy`: the beam of `macros/proton_beam_density.mac` with 320 bins of 1 mm
  and 20000 protons, in the three density modes.
- `materials_{nominal,nist,copy}.txt`: the table of phantom materials printed by the program.
- `phantom_materials.dat`: the material file of the reference phantom of exercise 2.
- `init_vs_materials.csv`: wall time to `/run/beamOn 0` and peak memory, one thread, with N density
  variants of lung, soft tissue and bone, in the modes `nist` and `copy`.
