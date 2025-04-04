Welcome to the wired-elements wiki!

Main points:
- There are elements
- Wire can connect two elements
- Elements can have multiple connections
- So each element can be connected to a random amount of another elements
- Net is multiple elements connected by wires
- Transitivity: if A element is connected to B, and B is connected to C, then A and B and C all in one net.
- Power source: if a net has a power source, then each element has power. Otherwise element has no power.
- Each element should have property: hasPower (true | false)

Additional points:
- No cyclic connections

Goal:
- Create a structure which can solve next task: we choose wire to be added or deleted, and all elements should change their hasPower if they loose or gain power.