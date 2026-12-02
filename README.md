# EXPERIMENT 4: SINGLE SERVER WITH INFINITE CAPACITY (M/M/1): (∞/FIFO)

**Date:** 18/11/2026

## 1. AIM

To find:

a) Average number of materials in the system.

b) Average number of materials in the conveyor.

c) Average waiting time of each material in the system.

d) Average waiting time of each material in the conveyor.

The arrival of materials follows a Poisson process with a mean inter-arrival time of 12 seconds. The service time of the lathe machine follows an exponential distribution with a mean service time of 1 second, and the additional service time of the robot is 7 seconds.

## 2. SOFTWARE REQUIRED

- Python
- Visual Components Tool

## 3. THEORY

Queuing problems are frequently encountered in everyday life. Examples include queues in cafeterias, libraries, banks and other service facilities.

In all these situations, customers or objects arrive for service and may experience delays when the service mechanism is busy.

Waiting lines cannot be eliminated completely, but suitable techniques can be used to reduce waiting time.

A long waiting line may result in the loss of customers to an organization. Waiting time can be reduced by providing additional service facilities, but this may increase the idle time of the service mechanisms.

### M/M/1 Queuing Model

M/M/1 is a single-server queuing model with:

- Markovian (Poisson) arrival process.
- Markovian (exponential) service-time distribution.
- One service facility.
- Infinite queue capacity.
- First Come First Served (FCFS) service discipline.

The calling source is considered finite in the original experiment description.

### Arrival Rate

The mean arrival rate per second is:

$$
\lambda=\frac{1}{\text{Mean Inter-arrival Time}}
$$

### Service Rate

The mean service rate per second is:

$$
\mu=\frac{1}{\text{Mean Service Time}}
$$

In this experiment, the total service time includes the lathe machine and robot service times:

$$
\mu=\frac{1}{T_L+T_R}
$$

Where:

- \(T_L\) = Mean service time of the lathe machine.
- \(T_R\) = Additional service time of the robot.

### Condition for Stability

For the M/M/1 queuing system to be stable:

$$
\lambda<\mu
$$

### Queuing Model Formulas

**1. Probability that the system is empty**

$$
P_0=1-\frac{\lambda}{\mu}
$$

**2. Average number of objects in the conveyor (queue)**

$$
L_q=\frac{\lambda^2}{\mu(\mu-\lambda)}
$$

**3. Average number of objects in the system**

$$
L_s=\frac{\lambda}{\mu-\lambda}
$$

**4. Average waiting time of an object in the conveyor**

$$
W_q=\frac{\lambda}{\mu(\mu-\lambda)}
$$

**5. Average waiting time of an object in the system**

$$
W_s=\frac{1}{\mu-\lambda}
$$

**6. Probability that the system is busy**

$$
P(\text{Busy})=\frac{\lambda}{\mu}
$$

Where:

- \(\lambda\) = Mean arrival rate.
- \(\mu\) = Mean service rate.
- \(L_q\) = Average number of objects in the queue.
- \(L_s\) = Average number of objects in the system.
- \(W_q\) = Average waiting time in the queue.
- \(W_s\) = Average time spent in the system.
- \(P_0\) = Probability that the system is empty.

## 4. PROCEDURE

1. Calculate the probability that the system is empty using:

   $$
   P_0=1-\frac{\lambda}{\mu}
   $$

2. Calculate the average queue length using:

   $$
   L_q=\frac{\lambda^2}{\mu(\mu-\lambda)}
   $$

3. Calculate the average number of objects in the system using:

   $$
   L_s=\frac{\lambda}{\mu-\lambda}
   $$

4. Calculate the average waiting time of an object in the conveyor using:

   $$
   W_q=\frac{L_q}{\lambda}
   $$

5. Calculate the average waiting time of an object in the system using:

   $$
   W_s=\frac{L_s}{\lambda}
   $$

6. Calculate the probability that the system is busy using:

   $$
   P(\text{Busy})=\frac{\lambda}{\mu}
   $$

## 5. PYTHON PROGRAM

```python
arr_time = float(input("Enter the mean inter arrival time of objects from Feeder (in secs): "))

ser_time = float(input("Enter the mean inter service time of Lathe Machine (in secs): "))

Robot_time = float(input("Enter the Additional time taken for the Robot (in secs): "))

lam = 1 / arr_time
mu = 1 / (ser_time + Robot_time)

print("--------------------------------------------------------------")
print("Single Server with Infinite Capacity - (M/M/1):(oo/FIFO)")
print("--------------------------------------------------------------")

print("The mean arrival rate per second : %0.2f" % lam)
print("The mean service rate per second : %0.2f" % mu)

if lam < mu:

    Ls = lam / (mu - lam)
    Lq = Ls - lam / mu

    Ws = Ls / lam
    Wq = Lq / lam

    print("Average number of objects in the system : %0.2f" % Ls)
    print("Average number of objects in the conveyor : %0.2f" % Lq)

    print("Average waiting time of an object in the system : %0.2f secs" % Ws)
    print("Average waiting time of an object in the conveyor : %0.2f secs" % Wq)

    print("Probability that the system is busy : %0.2f" % (lam / mu))
    print("Probability that the system is empty : %0.2f" % (1 - lam / mu))

else:
    print("Warning! Objects overflow will happen in the conveyor")

print("--------------------------------------------------------------")
```

## 6. SAMPLE INPUT

```text
Enter the mean inter arrival time of objects from Feeder (in secs): 12
Enter the mean inter service time of Lathe Machine (in secs): 1
Enter the Additional time taken for the Robot (in secs): 7
```

## 7. OUTPUT

<img width="783" height="395" alt="image" src="https://github.com/user-attachments/assets/53527717-d5e1-4ae9-9f1d-9e5aca83d892" />


## 8. RESULT

Thus, the average number of materials in the system and in the conveyor, and the average waiting time of each material in the system and in the conveyor are successfully calculated using the M/M/1 queuing model.
