
## Background
Timer is a so important component be needed in many projects to limit a action or to trigger an event, we used to start a thread or coroutine to implement one for rapid development. But some of you may encountered the scenario that requires lot of timers, like developing a restful server or a message server, then a high-performance timer is strongly needed. we got serveral options to choose:

*	Ordered Linked Timer List
* 	Heap Based Timer
*	Hashed Timing Wheels
*	Hierarchical Timing Wheels

And this documentation illustrates hierarchical timing wheels algorithm and an implemention of it.

## Algorithm

I drew some easy-understand diagrams which are time ordered to describe the algorithm, and some corresponding comments had been written next to the graphic content.  
Let's name a fixed internal of time going-by as **ticking**, naming a pre-set-able event as **tick** which be called _**timer**_ in common, and  **timer** presents the algorithm. So let's start with the case with simple 2 wheels.  

#### ticking 0
Assuming we got a clean enviroment and doing nothing at ticking 0.

![ticking0](https://github.com/singchia/go-timer/assets/15531166/118731bf-860f-47f5-8456-508f2e261d3d)

#### ticking 1
Calculate 2 5-ticking-after ticks's positions in wheels respectively and insert into right place.

![ticking1](https://github.com/singchia/go-timer/assets/15531166/88752c85-6ffb-4107-a54f-5033c3760575)


#### ticking 6
Since nothing special happened from ticking 1 to ticking 5, they've all omitted. At ticking 6, the **ticks** set at ticking 1 fired.

![ticking6](https://github.com/singchia/go-timer/assets/15531166/52a5d13a-3a52-438c-a3dc-368c6d0005f7)


#### ticking 7
Add another 3 **ticks** into timer.
![ticking7](https://github.com/singchia/go-timer/assets/15531166/d8de94b6-d029-4628-9bf4-d93647f85bbe)


#### ticking 8 
This ticking is important because it illustrates what happened when a lower wheel's ticking rotated back at position 0, and this, will raise the ticking of higher wheel.

![ticking8](https://github.com/singchia/go-timer/assets/15531166/b6f5d5cd-66d3-45cf-857f-38ce4a7e4e92)


#### ticking 24
Two ticks set at ticking 8 fired, one of them ended and another one be set into lower wheel.

![ticking24](https://github.com/singchia/go-timer/assets/15531166/a723df4c-c181-4cba-8124-e22631a90708)

#### ticking 27
The tick in wheel 0 fired.

![ticking27](https://github.com/singchia/go-timer/assets/15531166/aa9d7f88-c952-401c-a23b-5119c133be68)

#### ticking 56
The last tick set at ticking 7 fired and be set into lower wheel.
![ticking56](https://github.com/singchia/go-timer/assets/15531166/54b775fc-b0ef-4dd0-957f-dc7e81242583)

#### ticking 63
The last tick fired and ended.

![ticking63](https://github.com/singchia/go-timer/assets/15531166/43b69327-7e8a-4f30-a563-21e8cb176798)

#### ticking 64
Everything cleaned up as ticking 0.

![ticking64](https://github.com/singchia/go-timer/assets/15531166/4d350fe2-bafb-44a8-8ecc-2ba24be8d952)

## Implementation
see implementation in golang [here](https://github.com/singchia/go-timer)
