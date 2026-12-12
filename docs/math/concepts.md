## dot product

dot product gives you a number, relative to the vectors. it tells us how much the vector is in the direction of the other vector.

for two vectors of length 1, it equals to the cosine of angle between them. <img width="379" height="386" alt="Screenshot 2026-12-12 at 3 50 13 PM" src="https://github.com/user-attachments/assets/2026044b-087e-4ae6-b256-b2fa083d204e" />


dot(a,b) = (a.x * b.x + a.y * b.y + a.z * b.z)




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

> The change of rate of distance is velocity. dx/dt = v

> The rate of change of velocity is acceleration. dv/dt = a

### insider

> dt: dt is the time frame between each frame, we calculate data based on frame and between frame nothing exist. <u>it's like we are taking pictures at 1st frame and then at 2nd, nothing exist between these two snapshots </u>

#### Forces:
  1. Constant Force: Gravity = mg. it pulls downwards with the exact same force regardless of where the particle is or how fast it is moving.
  
  2. Position-Dependent Forces - F(Xn) # Xn is the current position # (-ve) Restoring Force, it tells the force to always be opposite.
     Spring and Cloth
     Hooke's Law F = -k . dx (depends on where the particle relative to it's rest position, The further away Xn stretches, the harder the spring pulls back)
     -k (k is a positive number that measures how stiff the spring or material is)

  3. Velocity-Dependent Forces -F(Vn) #Vn is the current Velocity.
     Air resistance and Spring Damping
     Fdrag = -c .Vn. A stationary particle (Vn = 0) feels zero air resistance; a fast moving particle feels a strong resistance opposite to it's velocity.

```python
def compute_force(self, x_n, v_n, mass): # self if it's a particle
  f_gravity = Vec3(0,-9.8,0)
  f_spring = -stiffness * (x_n - pos) #x_n is the current position, pos is the initial position
  f_drag = -damping * (v_n)

  return f_gravity + f_spring + f_drag

```
** why dX? because spring doesn't care where it is in this world, it cares how much it is stretched that's why we used change in position but only velocity in the f_drag.    



### Explicit Euler Integration
Forward Euler (look after but do nothing)

#### Update Velocity
v_new = v_old + a * dt # here Vn is the current velocity 
> Update velocity is used for the initial velocity for the next frame, next frame position will use this velocity for position.

#### Update Position
x_new = x_old + v_old * dt #here the force is distance based Xn and it's in the air so drag force will also apply.

```python
x_new = x_old + v_old * dt      #(move using the old velocity)
v_new = v_old + a * dt          #(accelerate using the force at the start)
```

<img width="960" height="350" alt="Screenshot 2026-12-01 at 8 40 04 PM" src="https://github.com/user-attachments/assets/a815f1fe-627a-4914-bd1c-f21c4ab38700" />

### Implicit Euler Integration
Backward Euler 

<img width="933" height="462" alt="Screenshot 2026-12-01 at 8 54 14 PM" src="https://github.com/user-attachments/assets/b58e0243-6e49-463d-81a8-fc006a0cf8f5" />


#### Update Velocity
Vn+1 = Vn + F(Vn,Xn) * dt (if g is force that is working then, implicit eular will be as same as semi-implict eular 100% identical)

#### Update Position
Xn+1 = Xn + dt * Vn+1 #here Vn+1 is the updated velocity

> now what if the particle has more forces?
  if the particle has spring force
  Pfinial = Pinital + (F(x_n+1) *1/m) * dt #but here we don't know the force after n+1(which is the after frame number, just representing n+1)


### Semi-Implicit Eular Integration 
Update Velocity first and then move with that velocity. 

Step 1: calculate the velocity based on the position.

step 2: update the position based on the new velocity (figuring out where it will be if it's moving with this velocity(change in distance/dt))

> so we are predicting the new position based on the velocity we calculated before.

<img width="949" height="309" alt="Screenshot 2026-12-01 at 8 47 17 PM" src="https://github.com/user-attachments/assets/c72b30e9-7f57-48b9-b292-755e3d320c36" />












