## math (predict_position)
Vnew = Vold + a * dt (based on v = u + at) #dt here is 1/frame (time per frame)
Vnew = Vold + (f/m)* dt (f = ma, a = f/m)

Pnew = Pold + Vnew * dt

(update_velocity)

velocity = (position - prev_position)/dt


## EULAR INTEGRATION
> numerical method to step positions and velocities forward or backward in time.

> The question they are answering: Given where a particle is right now(t), where will it be a split second later (t + dt?).

> They break the moment into two pieces 1. Update the velocity 2. Update the position. 

### insider

> dt: dt is the time frame between each frame, we calculate data based on frame and between frame nothing exist. <u>it's like we are taking pictures at 1st frame and then at 2nd, nothing exist between these two snapshots </u>

> Forces:
  1. Constant Force: Gravity = mg. it pulls downwards with the exact same force regardless of where the particle is or how fast it is moving.
  2. Position-Dependent Forces F(Xn) # Xn is the current position



### Explicit Eular Integration
Forward Euler (look after but do nothing)
#### Update Velocity
Vn+1 = Vn + dt * 


### Implicit Euler Integration
Backward Euler







