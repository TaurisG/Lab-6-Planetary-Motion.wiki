# Goal
The goal of this lab is to model the motion of a planet orbiting a star

# Overview
Here we'll use Euler's method to calculate Earth rotating around the sun before doing the same with two other planets and comparing our data to the same data using Euelr-Cromer's method.

## Necessary Functions
Initialize function:
```python
def initialize(x0,y0,v0x,v0y,tmax,dt):
  nsteps = int(tmax/dt)
  time = np.zeros(nsteps)
  x = np.zeros(nsteps)
  x[0] = x0
  y = np.zeros(nsteps)
  y[0] = y0
  vx = np.zeros(nsteps)
  vx[0] = v0x
  vy = np.zeros(nsteps)
  vy[0] = v0y
  return time,x,y,vx,vy
```

Distance function:
```python
def distance(x,y):
  r = np.sqrt(x**2 + y**2)
  return r
```

Calculate function, using an if statement to switch between Euler and Cromer seamlessly:
```python
G = 4*np.pi**2
def calculate(time,x,y,vx,vy,dt,cromer=True):
  for i in range(1,len(x)):
    r = distance(x[i-1],y[i-1])
    vx[i] = vx[i-1] + (-G*x[i-1]/r**3)*dt
    vy[i] = vy[i-1] + (-G*y[i-1]/r**3)*dt
    time[i] = time[i-1] + dt
    if cromer == True:
      x[i] = x[i-1] + vx[i]*dt
      y[i] = y[i-1] + vy[i]*dt
    else:
      x[i] = x[i-1] + vx[i-1]*dt
      y[i] = y[i-1] + vy[i-1]*dt
  return time,x,y,vx,vy
```

Plot making function:
```python
def make_plots(time,x,y,vx,vy):
  r = distance(x,y)
  v = distance(vx,vy) # Uses distance since it's the same equation
  plt.figure(figsize=(15,4))
  plt.subplots(1,3)
  plt.scatter(x,y,c=time,s=10)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')

  plt.subplot(1,3,1)
  plt.plot(time,x,'b-',markersize=3,label='X v Time')
  plt.plot(time,y,'r-',markersize=3,label='Y v Time')
  plt.plot(time,r,'g-',markersize=3,label='Radius v Time')
  plt.xlabel('Time (yrs)')
  plt.ylabel('X and Y Position / Radius (AU)')
  plt.legend()

  plt.subplot(1,3,2)
  plt.plot(time,x,'b-',markersize=3,label='X v Time')
  plt.plot(time,y,'r-',markersize=3,label='Y v Time')
  plt.plot(time,v,'g-',markersize=3,label='Velocity v Time')
  plt.xlabel('Time (yrs)')
  plt.ylabel('X and Y Position / Velocity (AU/yrs)')
  plt.legend()
```

The main function to run all of the prior functions together:
```python
def main(x0,y0,v0x,v0y,tmax,dt,cromer):
  time,x,y,vx,vy = initialize(x0,y0,v0x,v0y,tmax,dt)
  time,x,y,vx,vy = calculate(time,x,y,vx,vy,dt)
  make_plots(time,x,y,vx,vy)
  return time,x,y,vx,vy
```

Finally, all that's left is to run the function and plot the data:
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 5# time in years
dt = 0.01 # time step in years

main(x0,y0,v0x,v0y,tmax,dt,cromer=True)
```

## Adjusting the Model
First, we'll increase the initial velocity by one and see how it affects Earth's trajectory:
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi + 1 # initial y velocity in AU/yr
tmax = 3 # time in years
dt = 0.01 # time step in years

main(x0,y0,v0x,v0y,tmax,dt,cromer=True)
```

Next, we'll decrease the initial velocity by one and see how it affects Earth's trajectory:
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi - 1 # initial y velocity in AU/yr
tmax = 1 # time in years
dt = 0.01 # time step in years

main(x0,y0,v0x,v0y,tmax,dt,cromer=True)
```

Here, we'll test the stability of the model and see if it still holds up after multiple years:
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 4 # time in years
dt = 0.01# time step in years

main(x0,y0,v0x,v0y,tmax,dt,cromer=True)
```

## Euler v Euler-Cromer
By setting the value 'cromer' to false we can have the main function use the Euler method rather than the Euler-Cromer method.
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 4 # time in years
dt = 0.01# time step in years

main(x0,y0,v0x,v0y,tmax,dt,cromer=False)
```

## Adapting The Model
Here, we adjust our code to model the motion of planets other than Earth, This while statement will use the radii and time to orbit the sun(r and t) of each planet to calculate an initial velocity for the main function.
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
tmax = 3 # time in years
dt = 0.01# time step in years

r = [0.72,1.52,5.2,9.54,19.19,30.06]
t = [0,2.36,5,9,31.3,98.8]

i = 1
while i < len(r):
  v0y = (2*np.pi*r[i]/t[i])
  main(x0,y0,v0x,v0y,tmax,dt,cromer=False)
  i+=1
```