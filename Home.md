# time, movement and stats

ticks are every 20th of a second

one unit is a real-world meter

u = units  
t = tick

the world is grid-based, so decimal units do not exist  
for movement, there is an invisible accumulator  
movement only occurs when the accumulator is 1, and then it resets again to 0

walking speed is 0.07

pickup distance is 1u

players have saturation and hydration attributes, both of which max and start at 100  
s = saturation
h = hydration

players have short-term and long-term stamina attributes. long-term maxes at 100, short-term maxes at long-term  
ss = short-term stamina  
ls = long-term stamina

running uses 1ss/u  
jogging uses 0.2ss/u  
walking uses 0.05ls/u  
sneaking uses 0.01ls/u

short-term stamina regains over time at a rate of ls/3000ss/t at the expense of 0.00625ls/t (only while short-term stamina is not being consumed by an action)  
long-term stamina regains over time at a rate of 0.00035ls/t at the expense of 0.0015625s/t (only while long-term stamina is not being consumed by an action and short-term stamina is at max)

while sleeping, short-term stamina regains instantly with no long-term stamina expense, and long-term stamina regains at 0.0007ls/t

# combat and items

all items have a weight value  

w = weight  

one weight is equal to one gram  

people are only capable of holding 1000w without a backpack  
after holding more than 1500w a person becomes unable to run  
after holding more than 2000 they cannot jog  
after 2500 they cannot walk  
no more than 3000w can be carried  

melee weapons have range, damage, bleed and accuracy values
ranged weapons have small distance, long distance, damage, bleed and accuracy values

a melee attack is performed against someone within the range  
the accuracy value starts at that of the weapon, and is then affected by multipliers from effects  

a ranged weapon is performed against someone within line of sight and within long distance  
the accuracy value starts at that of the weapon
it is then multiplied by long distance / (long distance - (distance to target - small distance (capped below at 0)))  
and affected by multipliers from effects

in both cases, a random value from 0-1 is generated and if it is below the accuracy value, the attack hits

when an attack hits, a random value from 0-1 is generated and if it is below the weapon's bleed value, the bleeding effect is inflicted on the victim for (bleed - random value) * 12000 ticks  
in addition to any bleeding, the weapon's damage value is dealt to the victim

list of weapons:

axe: range 2, damage 50, weight 500, bleed 1, accuracy 90  
knife: range 1, damage 10, weight 50, bleed 0.6, accuracy 60  
pistol: ranged, damage 40, weight 200, bleed 0.4, accuracy 75