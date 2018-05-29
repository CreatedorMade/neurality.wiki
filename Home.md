# What is Neurality?
Neurality is based on [Gridworld](https://store.steampowered.com/app/396890/Gridworld/)'s creature brains. In Gridworld, any creature's brain is made up of various types of neurons that can input and output data dynamically from multiple sources. Neurality takes that concept and applies it to the layer-based system of neural networking. By creating custom neurons, the programmer gains the ability to control the specific function of the network while the library handles tasks like network creation and simulation.

# How to use Neurality
Neural network creation with Neurality is broken down into four steps.

1. Code custom neurons - Create classes that extend the `AbstractNeuron` class and implement functionality

2. Register custom neurons - Register the neuron classes with a `NeuralRegistry` object

3. Generate networks - Generate `NeuralMap`s from the registry, then transcribe them into `NeuralNetwork`s

4. Simulation - Use `setInput()`, `getOutput()` and `tick()` to simulate your networks

## Creating custom neurons
Neurality does not come with any actual neuron classes - `AbstractNeuron` is abstract and cannot be instantiated, while `EntryNeuron` and `ExitNeuron` are private and thus inaccessible. In order to add functionality, you must create your own neurons. Fortunately, this process is extremely easy.

Before we can create a neuron, however, we must discuss the structure of Neurality neurons. Each one is instantiated with a list of other neurons it will draw data from and a set of modifiers provided by the network. Modifiers are set and changed randomly, but their number and the bounds of their values are defined by the programmer. Think of each modifier as a 'knob' that Neurality can turn - you tell it how many knobs there are and how far they all can go, and the system takes care of the rest. Be aware while programming that neurons do not have a set number of inputs (only a maximum count that the programmer controls).

To start, let's create a new class that extends `AbstractNeuron`. If your IDE has the ability, you should auto-generate a constructor and inherited abstract methods. The result should look something like this:

```
public class ExampleNeuron extends neurality.AbstractNeuron {
	public ExampleNeuron(AbstractNeuron[] inputs, int maxInputs, double[] mods) {
		super(inputs, maxInputs, mods);
	}
	
	protected void start(double[] mods) {
		
	}
	
	protected double update(double[] data) {
		return 0;
	}
}
```

Before we start editing this class, it's important to remember that under no circumstances should the constructor's arguments change. If they do, it will result in a `NoSuchMethodException` when trying to register the class. If you want to perform setup processes, do so in the `start()` method, which is called immediately after the neuron is initialized. You might have noticed already that the `start()` method has one argument - an array of doubles. This is where the system inputs the neuron's modifiers. In the case of this array, you can control its length and be sure that it will always have that length, so things like `mods[10]` are okay if you specify 11 modifiers for your neuron (for some reason).

The update method is a little different. This method is called every time the neuron ticks. As an argument, it takes in the data from any input connections the neuron has. The value it returns will be used as the output of the neuron - any neurons that connect to it will use that number in their `update()` methods. Again, be aware that you only control the maximum number of inputs the neuron has - a neuron with 10 max inputs can have any number from 0 to 10, so take care when dealing with this array not to throw an `ArrayIndexOutOfBoundsException`. You should also try to keep this code as minimal as possible, since it might be run thousands of times per second.

Let's create an example neuron. Let's say that it takes in its inputs, adds them up, compares them to a threshold modifier, and then outputs a value modifier if the sum of its inputs is greater than the threshold modifier.

```
public class ExampleNeuron extends neurality.AbstractNeuron {
	public ExampleNeuron(AbstractNeuron[] inputs, int maxInputs, double[] mods) {
		super(inputs, maxInputs, mods);
	}
	
	double threshold = 0;
	double value = 0;
	
	protected void start(double[] mods) {
		threshold = mods[0];
		value = mods[1];
	}
	
	protected double update(double[] data) {
		double sum = 0;
		for(double d : data) sum += d;
		return (sum > threshold) ? value : 0;
	}
}
```

This kind of neuron is very useful in networks that perform simple tasks, like playing simple games and controlling turtles.

## Registering neurons
The first step to actually generating neural networks is to create a `NeuralRegistry`. Think of it as a set of rules - it tells the system what neurons to use, how often to use them, how to link them up and how to configure them. All this is done with the `register()` method. Let's register our `ExampleNeuron` - remember that it has 2 modifiers and really doesn't need a limit on input count.

```
NeuralRegistry reg = new NeuralRegistry(0.5, 3);
reg.register(ExampleNeuron.class, -1, 2, -1, 1);
```

The registry is constructed with two arguments - placement chance and complexity. Placement chance is a number from 0 to 1 that determines the chance that any one tile in a neural network will contain a neuron. Values of 0 will result in empty, useless networks, while values of 1 will result in full networks (which may not be desirable with larger ones). Complexity indirectly controls the number of input connections neurons will generate with. It should be greater than 1, with higher values generating on average more connections. A value of 1 will result in no connections, and a useless network.

Once the registry is constructed, you must register neurons with it. This is done by providing a `Class<>` object and some settings. When you register a neuron, the registry extracts a `Constructor<>` from the `Class<>` that you provide (which is why you must not modify the constructor that the neuron uses, as doing so would result in a `NoSuchMethodException` during constructor extraction).

The other parameters are some basic configuration parameters. In order, they are as follows:

Type & name | Description
---|---
int maxInputs | The maximum number of inputs that the neuron may have. This value may be set to -1 to allow an infinite number of inputs.
int modCount | The number of modifiers the neuron has.
double maxModValue & double minModValue | The max/min values that any of the neuron's modifiers may have.

## Generating networks
To actually create a network that contains neurons, you must generate a map and then generate a network from the map. This is done by constructing a `NeuralMap` using the registry from earlier. Think of the map as a blueprint for a network - it contains the instructions to build one, but does no work itself. The map constructor takes several arguments, which are as follows, in order:

Type & name | Description
---|---
int width | The number of layers. As a rule of thumb, the more layers there are, the more things the network can do.
int height | The size of each layer. As a rule of thumb, larger layers mean more capacity for multitasking.
int inputs | The number of inputs, which are used to give the network data.
int outputs | The number of outputs, which are used to get data from the network.

Let's make a network with 15 inputs, 5 outputs and 50 layers that are 10 neurons wide:

```
NeuralMap map = new NeuralMap(reg, 50, 10, 15, 5);
```

It's that simple. Now we make a network from this map, which omits any unnecessary details for optimization. Here's how:

```
NeuralNetwork net = new NeuralNetwork(map);
```

Again, it's that simple. Now you have a randomly generated network that you can give data to and get data from. It might not be very useful however. You may want to add an evolutionary aspect to your simulation to encourage networks to work towards one specific goal. This is done by generating new neural maps as slightly mutated copies of other maps. To do this, you must use the other constructor of `NeuralMap`, which takes another map and an `int`:

```
NeuralMap child = new NeuralMap(map, 250);
```

The `int` is the amount of radiation to blast the new map with. Higher values result in more mutations and thus more differences between children and parents, while lower values result in more similarity between children and parents. Values of 0 will result in an exact copy of the parent network. The resulting child network can be treated just like any other - it can be transcribed and copied ad nauseam.

## Simulating networks
Once you have a `NeuralNetwork` object, the rest is simple. To give it data, call `setInput()` with an `int` specifying the index of the input, and a `double` specifying the value to set it as. Once you've given it data, call `tick()` on it to make it process the data. This will result in all neurons processing their data. Because of Neurality's stack-based design that limits neuron inputs to neurons lower in the stack, all input data can be completely processed in one tick (unless you have created any neurons that hold on to data longer than one tick). And finally, to get data out of a network, all you need to do is call `getOutput()` with an int specifying the index of the output to retrieve.

For example, let's say we've created a [Flappy Bird](flappybird.io)-esque game that we're training neural networks to play. In the game's update loop, we might have the following code:

```
net.setInput(0, birdHeight);
net.setInput(1, birdVelocity);
net.setInput(2, pipeDistance);
net.setInput(3, pipeHeight);
net.tick();
bird.tapped = net.getOutput(0) > 0;
```

This code gives the network a bunch of data about the game state, then `tick()`s it (to make it process said data), and finally gets an output from it (that is hypothetically linked to the game's only control).

## Further reading
Now that you know how to make networks, you'll need a scoring system to train them. Neurality works best with the build-test-mutate-repeat loop described in CGP Grey's [How Machines Learn](https://www.youtube.com/watch?v=R9OHn5ZF4Uo) video and implemented in Code Bullet's video on (training networks to play the chrome dinosaur game)[https://www.youtube.com/watch?v=sB_IGstiWlc]. It also works well with the "reproduction as scoring" system implemented in [Gridworld](https://store.steampowered.com/app/396890/Gridworld/). However you go about it, it all depends on if your networks have a clear goal and a way of accomplishing it. Don't expect networks to evolve immediately - have patience, and, when that's not possible, adjust parameters like map size and radiation. And most importantly, if they don't work, just call them art.