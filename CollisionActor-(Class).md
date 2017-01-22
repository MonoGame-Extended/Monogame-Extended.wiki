# CollisionActor Class

>**Namespace:** [MonoGame.Extended.Collisions](https://github.com/craftworkgames/MonoGame.Extended/wiki/MonoGame.Extended.Collisions-(Namespace))  

>[Methods](#methods)  
[Method Detail](#method-detail)  

## Methods

[public CollisionActor](#constructorDetail)(IActorTarget)  
<sub>Constructor</sub>

[public void OnCollision](#onCollisionDetail)(CollisionInfo info)  
<sub>Defines how an IActorTarget responds to collisions</sub>

## Constructor Detail

<a name="constructorDetail"></a>
**public CollisionActor(IActorTarget actor)**  
Description here.

Parameters  
* actor - An object whose class implements the IActorTarget interface

## Method Detail

<a name="onCollisionDetail"></a>
**public void OnCollision(CollisionInfo info)**  
Defines how an IActorTarget responds to collisions

Parameters
* info - A CollisionInfo object that describes the object with which the actor has collided and how far the actor has collided with the object
