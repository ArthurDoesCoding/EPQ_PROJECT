# Research Log

# Sources

## Quantum Computing sources

- **[But What is quantum computing? (Grover's algorithm)](https://www.youtube.com/watch?v=RQWpF2Gb-gU&t=19s)**
  **_Author: 3Blue1Brown - Youtube_**
  _Watched: 20/10/26_
  - Quantum computing is distinct to parallel processing in terms of consequences. Must avoid this misconception in essay.
  - State != what is read on QC
  - Read value is fundamentally random with respect to some probability distribution affected by the specific program run.
  - Never possible to find the prob dist, only can measure a result and infer the most likely solution that could result in this output
  - After reading, only that value can be read from memory, as dist collapses from superposition to a single value on read.
  - Prob dist represented as state vector. in 2^k dimensions, with k as num qubits.

- **[Where my explanation of Grover's algorithm failed](https://www.youtube.com/watch?v=Dlsa9EBKDGI)**
	_Author: 3Blue1Brown - Youtube_
	Watched: 21/10/26_ - 08/12/26
	- Grover's algorithm allows solutions to be determined where the rules are easy to check, but not easy to find.
	- sqrt(n) speedup over checking all possibilities
	- For any boolean classical algorithm, a quantum equivalent can be constructed that multiplites the component of the vector by -1 where the value is true, and leave it unchanged otherwise.
	- Probability state superposition can be stated as a weighted sum of sqrt(mag(probabilities)) of each basis vector, from which the output is sampled 
	- $x\ket0 + y\ket1 =[z]=> xZ\ket0 +yZ\ket1$ (linearity)
	- A function result can be modelled by looking at what it would do to each basis vector, as above.
	- Output = scaled sum of result.
	- NOT acting in parallel (linearity is a property, not an instruction)
	![](screenshots/grover2.jpeg)
	![](screenshots/grover1.jpeg)

## Gradient Descent & LLM training


## Quantum Gradient Descent Sources

# Notes

# Conclusions
