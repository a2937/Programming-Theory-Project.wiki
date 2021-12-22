The RandomizeColor() method hid implementation details to all consumers of the class. 
In the demonstration all the button knows is that a method called RandomizeColor() exists and 
doesn't care how it is implemented. And internally it calls it's own ChangeColor() function 
to perform the action. 