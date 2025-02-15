In this week's lab, we learned how to use Python to build the Euler Method for Integrating Ordinary Differential Equations.

To begin with, we will build the Euler Method (N(t+Δt)≈N(t)−(N/τ)Δt) with Python.
```python
def initialize(N0, tau, tmax, dt):
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps)
  n_nuclei = np.zeros(nsteps)
  n_nuclei[0] = N0
  return t, n_nuclei
def calculate(t, n_nuclei, dt, tau):
  for i in range(1, len(t)):
    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
    t[i] = t[i-1] + dt
  return t, n_nuclei
```
Then, we can run the code using our data.

In order to see if the Euler Method can provide accurate data, we will define the analytic solution.
```python
def analytic(t):
  return N0 * np.exp(-t/tau)
```
Then we can plot a graph to have a visual compare
```python
plt.plot(t, n_nuclei, 's', color='black', markersize = 4, label = 'Euler')
plt.xlabel('Time (s)')
plt.ylabel('Number of Nuclei')
plt.title('Number of Nuclei vs. Time')
t = np.linspace(0, tmax, 1000)
plt.plot(t, analytic(t), color='Yellow', label = 'Analytic')
plt.legend()
```
![Untitled](https://github.com/user-attachments/assets/f8f5db5e-6d5f-4739-ac05-291609282633)
