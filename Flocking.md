# Flocks
- First developed by Craig Reynolds in 1987.
- Animals groups together for defence against predators, effective search for food, social activities, effective locomotion, etc.
- Often there are no size limit to a flock.
- Behaviours – collision avoidance, velocity matching, flock centring.

# Algorithm
- Each boid has a position p, velocity v and force f.
- When calculating the forces of a boid, a list of its k neighbours within radius r must be found.
- Distance between boids i and j: `dij = sqrt((pix – pjx)^2 + (piy – pjy)^2 +(piz – pjz)^2)`.
- Weighted inverse square centroid between boids i and j: `wij = 1 / (dij^2 + E)`.
- Flock centring force: `ffc = sum_from_1_to_k(wi * (pi – p)) / sum_from_1_to_k(wi)`.
- Collision avoidance force: `fca = sum_from_1_to_k(wi * (p – pi))`.
- Velocity matching force: `fvm = sum_from_1_to_k(wi * (vi – v))`.
- Wandering force: `fw = random(x, y, z)`.
- Sum of all forces: `fall = wfc * ffc + wvm * fvm + wca * fca + ww * fw`, where weights are scalars and forces are vectors.
- Simulation:
`for each boid i:
	calculate forces fi and store with boid;
for each boid i:
	v’ = v + delta(t) * fi;
	p’ = p + delta(t) * ((v + v’) / 2);
`.