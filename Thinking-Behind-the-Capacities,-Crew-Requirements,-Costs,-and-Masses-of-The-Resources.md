
There are a number of bits that need to be tweaked with care.  The following or more or less
a justification of the current state of affairs.

When looking at resources, there's an arbitrary "Unit" - which is a number that's just made up.
Each resource also has a density, which is defined in Resources.cfg, and a unitsPerVolume, that
is used by B9 in TankTypes (PKS-B9TankTypes.cfg).  The other numbers to think about are the crew
requirements (in the PksRequiredCrew module descriptors) and the capacity of the part (in
PksTieredResourceConverter).

A "Unit" is a completely arbitrary unit of measure, and so it's chosen to be the amount of snacks
a Kerbal will consume in a day so that players can get easily eyeball how much stuff to bring.
Similarly, a "Unit" of "Fertilizer" is enough fertilizer to make one unit of snacks.

For Hydroponics, the idea is that the Kerbals' waste is being fed back into the system and
so fertilizer, whatever it is, weighs a small fraction of what a snack does, unit-for-unit.

So, let's make up some numbers:
   
1.  A kerbal consumes 2kg (roughly 4.4 pounds) of snacks per day.
2.  The KRDA-O200 Cargo Container is about as big as maybe 1.5 Mk1 command pods, and I'm
    eyeballing it as being able to hold about 95 days worth of food.  That puts its mass
    at 190kg or .2t.  By comparison, the FL-T200 Fuel Tank is roughly the same volume,
    and it carries 1t of fuel.  That seems a bit awkward at first, but LO2 is a little
    bit denser than water, which is plenty dense, so the number seems workable.
3.  The KRDA-O200 Cargo Container has a base volume of 950 units (which look to be about
    a liter which is 1/1000 of a cubic meter).   If we want to have it fit 95 units,
    that means we need 10 units of volume (liters) for each snack.  That means the
    B9_TANK_TYPE.Resource[name=Snacks*].unitsPerVolume needs to be .1.  The 10liters
    per day thing seems a bit steep, but really the problem is mainly that the cargo
    container would need to have a 
4. As stated, density, RESOURCE_DEFINITION[name=Snacks*].density, is in tons/unit, so
    it's just 2kg*.001ton/kg or .002t/unit

And if we ballpark fertilizer as being a tenth the mass of a snack, and, for entertainments
sake, twice as dense, then its "density" is .0002t/unit and its unitsPerVolume is 10*2*.1 = 2.

The density of the supplies is a bit low, but I think the fix, if one were to make it would
be to modify the tank so that it's got less interior space (insulation, e.g.).  I don't
know for sure how to do that with tank configurations today, but perhaps someday...

Now, as to the labor:  It seems like it ought to take no more than 1 kerbal in 4 to produce
the food.  Also, just by eyeball, the parts that we get in StationPartsExpansionRedux all
look to be about the same size and look to me like it ought to support 2 kerbals each.
So, on the surface of things, that'd seem like we should put the "capacity" of those parts
at 2, and the crew requirement at .5.

Practically speaking, the way the math works out, at early tiers the module can support
almost 5x as many kerbals as it does at the max tier, because each kerbal eats way less of
the produce.

At this point, the best answer seems to just let that ride, even if it does mean that parts
become more labor-intensive as they mature.

For farming, we want to make it about twice as productive so that the crew can produce enough
food while landed to take with them on the return trip.  The planetary greenhouse that comes
from PlanetaryBaseInc looks the part, but it's kindof small looking, so it gets the same
productivity as the greenhouse parts but takes half the manpower.

The drill is kindof a strange egg for the base because in mid-to-late game, we want it to be
sortof a magical part because we want a very small number of kerbals to go out in a rover and
pick some stuff up without having to make a big annoying multi-day time-warp with all the
hassles of the day-night-cycle electrics in KSP.  It would also be kindof nutty if the mass
of the mined stuff was less than the mass of the final product.  Yet we don't want to have
to have hugely massive loads of ore traveling around either.

Best way forward I can see is that there's basic dirt that gets mined up around the base and
special sauce that you go and get.  If you go that way, then you don't need to store what the
drill produces at all, and so you don't have to care what its mass & density are.

For the Shinies factory, it doesn't matter at all what number we choose since we can fudge
for whatever mass and value later.  Since the numbers are so arbitrary, we might as well say
that the productivity of shinies factories equals fertilizer factories.  For no good reason,
we can declare the shines to have half the volume and twice the density of snacks.  Value is
the more important measure, but still, there's no real money problem in KSP, so we might as
well be generous.  The average ship costs ~120000 credits, and if you made an effort to
create shinies at all, you could make 1200 in a mission, so we could call T0 100 cash per
shiny at Tier-0 and ramp it up by doubling it at each tier.  If you take the time to haul a mess
of T5 shinies, you deserve to get paid, I suppose.

# Hydroponics and mass-efficiency

_The numbers quoted in this section are for a release that will come after 3.0.  Prior to that,_
_the masses of the hydroponics parts and the mass of fertilizer were different._

PKS tweaks the masses of the SSPX "Greenhouse" and "Aquaculture" parts that have been repurposed
as PKS "Hydroponic" parts.  The goal is to provide a game-balanced part that sorta looks like it
could do the work it's claiming to do.  SSPX provides us with 2 beautiful greenhouse parts, one at
2.5m and one at 3.75m and a "Aquaculture" part with the same size characteristics of the 3.75m "Greenhouse"
but being substantially more massive.

To put some numbers on this, a kerbal uses one snack per day, and each snack is 2kg, so if you
just throw a mess of snacks in a container, the mass you'll need is 2kg/kerbal/day.  If you're
using Tier-3 hydroponics, then the math gets more complicated.  Let's use Tier-3 as our example,
and tier-3 has an "efficiency" of .75 - so each kerbal uses .25 units of snacks and .75 units
of hydroponics, which translates to .75 units of fertilizer. A unit of fertilizer is .1kg, so
usage per day is .25*2+.75*.1 or .575kg/day.  The whole hydroponic part weighs 4250kg, and
but it can support 4/.75=5.333 kerbals, so for one kerbal, you have to push 796.875kg worth
of hydroponic part to get that 1.425kg/day savings.  What that means in practical terms is that
to make lugging the hydroponic part worth it, your voyage would have to last 796.875/1.425=559.2105
days.  (Though, practically speaking, it's worse than that, as the hydroponic part still costs
you big on the capture burn, but an empty snack container does not).

A ~600 day break-even point seems too high.  Even if you take it up to Tier-4,
the numbers still don't favor Hydroponics for a Duna mission (let alone an Eve mission).

Given that PKS bakes all life support requirements into "Snacks", we have to say that the ton
of hydroponic stuff required per kerbal isn't unreasonable if you say that it's the complete
life-support system for a kerbal.  I'm not aware of what the ISS numbers are, but I'd bet it's
not far out-of-line with that.

Perhaps snacks should weigh 3kg rather than 2 - meaning the tier-4 equation becomes
(4250/(4/.9))/(3-(.1*3+.9*.1)) or 366 days, which would make it almost good for Duna.
But the rub of it is this - to get to a 300-day break-even point, you have to have a
mass-savings of part-mass/300days in this case roughly 3.5kg, which would pretty much
dictate a 4kg/day snack pile.  That seems excessive.  Or we could cut the effective
part-mass in half, which seems out of line as well.

The core of the problem here might just be that life-support has been over-simplified
in this model and that it will never, really make sense to use the hydroponics parts
for interplanetary travel (at least for the inner planets).  But on the other hand,
those inner planets are already pretty cheap to get to, in terms of delta-v, so people
who are min-maxers can carry on trucking huge amounts of snacks around and those who
just like the aesthetic of hydroponics can carry on using them.


