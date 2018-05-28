# What is Neurality?
Neurality is based on [Gridworld](https://store.steampowered.com/app/396890/Gridworld/)'s creature brains. In Gridworld, any creature's brain is made up of various types of neurons that can input and output data dynamically from multiple sources. Neurality takes that concept and applies it to the layer-based system of neural networking. By creating custom neurons, the programmer gains the ability to control the specific function of the network while the library handles tasks like network creation and simulation.

# How to use Neurality
Neural network creation with Neurality is broken down into four steps.

1. Code custom neurons - Create classes that extend the `AbstractNeuron` class and implement functionality

2. Register custom neurons - Register the neuron classes with a `NeuralRegistry` object

3. Generate networks - Generate `NeuralMap`s from the registry, then transcribe them into `NeuralNetwork`s

4. Simulation - Use `setInput()`, `getOutput()` and `tick()` to simulate your networks

## Creating custom neurons
>Neurality does not come with any actual neuron classes - `AbstractNeuron` is abstract and cannot be instantiated, while `EntryNeuron` and `ExitNeuron` are private and inaccessible. In order to add functionality, you must create your own neurons. Fortunately, this process is extremely easy.

To start, let's create a new class that extends `AbstractNeuron`. If your IDE has the ability, you should auto-generate a constructor and inherited abstract methods. The result should look something like this:

```
public class ExampleNeuron extends neurality.AbstractNeuron {
	public ExampleNeuron(AbstractNeuron[] inputs, int maxInputs, double[] mods) {
		super(inputs, maxInputs, mods);
		// TODO Auto-generated constructor stub
	}

	@Override
	protected void start(double[] mods) {
		// TODO Auto-generated method stub

	}

	@Override
	protected double update(double[] data) {
		// TODO Auto-generated method stub
		return 0;
	}

}
```

(page wip)