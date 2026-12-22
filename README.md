# What is physics?

Physics is the *direct* study of reality itself. It's predicated on [mathematics](https://github.com/rossgk2/naturalphilosophy), that understanding of the abstract rules which govern all other rules, but goes further, searching for the discovery of deep, compelling reasons, or *laws*, that explain why phenomena- like the ripples of water in a pond- happen the way they do.

Since mathematics allows for the possibility of *all* physical worlds, it is always necessary to make some basic assumption about the nature of *our* reality when postulating the universal laws of Nature. A fact about our reality cannot be derived from ignorance of our reality. Something cannot come from nothing.

## Classical mechanics

In the late 1600s, [Isaac Newton](https://en.wikipedia.org/wiki/Isaac_Newton) formalized an assumption about our reality and presented humanity's first resoundingly successful theory of Nature. Reinterpreted from the modern point of view, Newton's core assumption is that a certain *quantity of motion* is conserved. His theory, which is nowadays referred to as *Newtonian mechanics*, or *classical mechanics*, essentially consists of defining *force* as that which changes the quantity of motion, and leads to concepts like *momentum*, *energy*, *torque*, *voltage*, and *power*. 

This is but a hint at how classical mechanics permeates our world in a way like no other science. For we are often in a situation when some macroscopic thing is exerting a classical *force* by pushing or pulling on something else- we might be walking (by pushing off of the floor), riding in or driving a car (which rotates its wheels to push backwards on the ground), exercising (by pushing and pulling heavy objects), sitting still (while the support of the Earth balances out its own downwards pull), or meandering through the tides (caused by the pull of the Moon on the Earth's surface) as the Sun, ever-present (because its pull causes the Earth to orbit it) casts a scene. And for even when nothing macroscopically classical is occurring, whatever is can still usually be explained in terms of classical notions. The *electricity* that powers our lighting and computers can be understood extremely accurately in terms of classical *forces*, for example. And for *even* if we stumble onto something truly bizarre that defies the known laws of Nature... well, this only happens when the classical theories have uncovered enough of reality that incompleteness in our understanding can reveal itself. The existence of subatomic particles, for example- the key to understanding the incomprehensible quantum inner workings behind the different *chemical substances* of our world- was only discovered as a result of assuming that particles on the atomic scale fly around in the usual, intuitive way; *only* after we knew about subatomic particles did "impossibilities" begin to be observed. So, truly, the bizarre can only be approached and appreciated by first knowing the normal, the usual, the intuitive. Truly, the classical surrounds us and penetrates us; truly, it binds our world together.

The great *beauty* of classical mechanics is that this extremely far-reaching and practical grasp of reality follows *naturally*, from extremely *elementary* observations of the world. One only needs to suspect notions of "mass" and "force", to notice that things on a ship moving at a constant velocity are essentially the same as on solid ground[^2], to connect an apple falling from a tree with the gradual motion of certain bright dots in the night sky... the rest is natural reasoning. The world reveals itself, as it seems it should[^3]. Now it *of course* took great discernment to identify these facts as the important ones, and to produce that reasoning for the first time, but the observations are so accessible, the reasoning so elegantly natural, it is tempting to imagine one could independently derive it all themselves, if only they stretched their capabilities.

[^1]: Consciousness is another matter. It's impossible to prove there is a correspondence between material things that have the machinery we associate with consciousness and actual consciousness. 
[^2]: It is arguably pretty intuitive to assume that the "force" experienced by an object is (very specifically) the instantaneous rate of change in some conserved "quantity of motion", and (somewhat vaguely) the "mass" of the object multiplied by some measure of how much the object is being influenced, i.e., multiplied by some time-derivative of the object's position function. If one does assume this, then noticing "phenomena on a ship moving at constant velocity are essentially the same as they are on solid ground" is equivalent to concluding that the quantity of motion is mass times velocity. Thus, making that observation about the ship is in some sense equivalent to arriving at Newton's core assumption.
[^3]: It's worth noting that there was no guarantee that the world would ever be something we could scientifically comprehend. Non-human animals have no chance of scientifically comprehending physics, and it could have been the same for us. And... maybe it is! Maybe our understanding is an illusion of understanding... for, it seems likely that our science is to reality as the instincts of an animal are to our science. Just like other animals, we navigate the world in the way natural to us, seeing as far as we can... and we do no more than that.

## Electricity

I always felt that the theory of electricity and magnetism, or at least the way it was presented to me, lacked the same spirit, primarily, because it was never made obvious what the first observations were! *Somehow*, we live in a world where we have …, where we depend on …. But how did we get from not having these things to having them? What did we stumble upon in Nature that begun the unfolding of this thread that, by the time I was born, was extremely far along? Surely, it can’t have just been static shocks! That seems far too little to go off of.

## Modern physics

In the early 1900s, humans had been investigating electromagnetism and matter on the atomic level, and finding extreme situations in which Newton's assumption did not hold. The assumption- that a certain quantity of motion is conserved- broke down for extremely fast things and extremely small things.

That this assumption breaks down itself seems an impossibility. And yet it *does* break down in various scenarios, and propagate more seeming impossibilities into the world that we can experimentally verify. Yes, time really does slow down from the perspective of moving observers. Yes, it is truly impossible to know both the position and velocity of a particle.

It's my belief that to truly understand these impossibilities, one has to deeply understand what would happen in an idealistic, classical world, to see how that precise accounting of human intuition about Nature- classical mechanics- explains the familiar aspects of our existence. One has to see how, when we *only* have access to the most accessible and universal of observations, it really the *only* theory that can arise- that the only reason we have realized that the "assumptions" of classical mechanics are *assumptions* at all is because they have been pointed out to us by the reality classical mechanics itself made us aware of.

# This repository

Unfortunately, most textbooks on modern physics obscure what should be a profound intellectual journey by blurring the lines between assumptions and definitions... and sometimes even facts. When it comes to facts, physics texts do tend to be better than their pure math counterparts about deriving facts over the course of a narrative, rather than treating them as mere items on a to-do list to be [conjectured-and-proved](https://github.com/rossgk2/physmath?tab=readme-ov-file#specifics-of-pedagogy), but the later still sometimes does happen. The "work-energy theorem", for example, is often conjectured-and-proved- presented as if it were the kind of thing someone would think to randomly guess- when really, it is the kind of thing that comes directly from a natural derivation[^4].

[^4]:The correct approach is to define kinetic energy of a particle to be the total work done on a particle by all forces, and to use an integral to compute the change in kinetic energy. The result is the suual formula $\frac{1}{2}mv^2$.

So that students can walk the journey they deserve, I've created a minibook on classical physics. 

While the minibook on classical mechanics is the main content of this repository, I've also included my notes on special relativity, which are much shorter, but should also be pretty helpful.

## Minibook on classical physics

Other books on classical physics introduce the fundamental notions (force and inertial reference frames) quickly, by leaning on the crutch of handwavy intuition. This minibook aims to elucidate things which are glossed over by such approaches, and which are even obscured in Newton's original statement of his laws. In the minibook...

* We begin everything with the axiom that total momentum is conserved in isolated systems.
* We *don't* start things off with the definition of unbiased perspectives (inertial reference frames), as this begs the question "How would you know to expect that perspectives can be biased?''
* **We explain why $\mathbf{F}_{\text{tot}} = m\frac{d^n\mathbf{x}}{dt^n}$, where $n = 2$, is the proper definition of force, and why no other $n$ works.** 
  * In the course of doing so, we explain how sometimes even experienced physicists attempt to justify proving the law of conservation of momentum as the consequence of a definition, thus trying to conjure something from nothing- which can't be done! (When physicists seem to have successfully conjured something from nothing in this case, it is only because they have unwittingly, very subtly, assumed that the systems we *perceive* to be isolated are actually indeed isolated systems.)
* We certainly don't immediately and with no explanation assert that unbiased perspectives travel with constant velocity relative to each other. Instead, we take the experimental truth which is really at the heart of things- the law of conservation of momentum- as axiom, use this truth to derive that there do indeed exist unbiased perspectives, characterize them, and thus derive that unbiased perspectives travel with constant velocity relative to each other.

After the minibook gives an improved presentation of Newton's laws, we present the original Newton's laws (and definitions, which are too commonly forgotten!) for comparison. It's awe-inspiring and humbling to think about Newton grappling directly with the nature of reality as humans were just starting to get a sense of mathematics. Now, we may stand on the shoulders of his Giant.

### Sections after the discussion of Newton's laws

There are a couple more sections after the several on Newton's laws:

* Energy
  * This section does a good job of showing how the definition of kinetic energy naturally arises, rather than using the [conjecture-and-prove method](https://github.com/rossgk2/physmath?tab=readme-ov-file#specifics-of-pedagogy) which is usually used to explain it. 
* Rotational dynamics
  * This section has my thoughts on various ways to derive the definition of torque in a first-principles, not pedagogically circular way.
* Analytical mechanics
  * In this section I describe the typical unmotivated approach of randomly claiming that the integral of $T - U$ is minimized by Nature, and how there is a better approach: derive a scalar equivalent to the vector equation that is Newton's second law, called d'Alembert's principle; then change coordinates, derive the differential Euler-Lagrange equations; then derive that the integral of $T - U$ is minimized.
* Discovering special relativity

## Notes on special relativity

My notes on special relativity describe how to arrive at the core theoretical tool of special relativity, which is an inner product space with inner product, called *the Minkowsi metric*, inducing the norm $||(ct, x, y, z)|| = (ct)^2 - ||(x, y, z)||^2$. Usually, explanations of special relativity start by assuming the Minkowski norm as a given, and thus obscure the core intuition of the theory.
