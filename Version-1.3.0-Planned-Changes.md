# **Detailed Future Plans;**

## **Table Of Contents**
 * [_**Info / Key**_](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#infokey)

 * [_**Plans**_](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#plans)
   * [**Minor / General**](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#-bug-fixing-for-spellinggrammar-errors-reported-in-v12xp)
   * [**New Pilot Contracts**](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#new-mission-profiles-for-pilot-trainingn)
     * [_Boot Camp_](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#-boot-camp-contract-n)
     * [_Entry Level Atmospheric Training_](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#-entry-level-training-contract-t)
     * [_Intermediate Level Atmospheric Training_](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#-intermediate-level-atmospheric-training-contract-t)
     * [_Intermediate Level Orbital Training_](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#-intermediate-level-orbital-training-contract-n)
     * [_Advanced Level Orbital Training_](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#-advanced-level-orbital-training-contract-n)
   * [**New  Engineer Contracts**](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#new-mission-profiles-for-engineertraining-n)
     * [_Boot Camp_](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#-boot-camp-contract-n-1)
     * [_Entry Level Training_](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#-entry-level-training-contract-n)
     * [_Intermediate Level Drill Training_](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#-intermediate-level-drill-training-contractn)
     * [_Advanced Level Orbital Maintenance Training_](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#-advanced-level-orbital-maintenancetraining-contractn)
   * [**New Scientist Contracts**](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#new-mission-profiles-for-scientisttraining-n)
     * [_Boot Camp_](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#-boot-camp-contract-n-2)
     * [_Entry Level Training_](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#-entry-level-training-contract-n-1)
     * [_Intermediate Level Science Collection Training_](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#intermediate-level-science-collection-training-contract-n)
     * [_Advanced Level Orbital Science Training_](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#-advanced-level-orbital-science-training-contract-n)
   * [**New Craft For Contracts**](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#design-stock-crafts-for-use-in-contractst)
   * [**Other Stuff**](https://github.com/Mark-Kerbin/Kerbal-Academy-Contract-Pack/wiki/Version-1.3.0-Planned-Changes#other-stuff)


## **Info/Key;**

* (P) This is planned for 1.3 but not necessarily going to happen
* (T) This is in testing for 1.3
* (R) This is ready for 1.3
* (N) Planned And Required For 1.3 Release
* (TBD) Planned Feature But Not Currently Worked On

# **Plans;**

### * Bug-fixing for spelling/grammar errors reported in v1.2.x (P)
### * Re-balance Contract Pricing (N)
 * Contract pricing will now be generated on new factors such as next kerbal hire cost, contract difficulty and possible 
   experience gained.
### * Add updated logos (P)
 * Working on a new flag a logo to replace the older one. 
 * Old flag will live on as Legacy
### * Add mission patches (P)
 * Mission patch for engineer training
 * Mission patch for pilot training
 * Mission patch for scientist training
### * Kerbalize contract descriptions (P)
 * Just want to make the contract descriptions a bit more kerbal and in universe sorta
### * Split up all contracts into profession specific ones. (N)
 * This will lead to more contracts and file size, but user friendly-ness will be worth it. 


## **New Mission Profiles For Pilot Training (N)**

 ### * _Boot camp Contract_ (N)

   * Spawn New Kerbal + Training Aircraft On Island
   * Contract will also pick a mentor from the roster who will need to be in the aircraft with the recruit, this will 
     necessitate flying said mentor over.
   * Contract will check that both mentor and recruit are in a specific craft land at the island runway
     3-5 waypoints (TBD) will be generated and the training craft will have to be flow through them
     * Waypoints will be somewhat far apart (5-8 Km), all below 6 km in altitude
     * Must be flown in order
   * After waypoints are flown through, the craft will need to be landed on the main runway. Safely
   * This contract WILL advance the recruit to level 1

 ### * _Entry Level Training Contract_ (T)

   * Picks Kerbal Level 0 to 2 from roster
     * Checks for level 0 to 2.9
   * Picks Mentor from roster at least 1 level ahead of trainee
     * Only checks for integers to a level 2.9 trainee could get a level 3.0 trainer
   * Mentor and trainee will have to be on a plane on the runway, players choice.
     3-5 waypoints (TBD) will be generated and the training craft will have to be flow through them
     * Waypoints will be somewhat far apart (5-8 Km), all below 6 km in altitude
     * Must be flown in order
   * After waypoints are flown through, the craft will need to be landed on the main runway. Safely

 ### * _Intermediate Level Atmospheric Training Contract_ (T)
  
   * Picks Kerbal Level 1 to 3 from roster
     * Checks for level 1.5 to 3.5
   * Trainee will have to be in a plane on the runway, players choice.
     3-5 waypoints (TBD) will be generated and the training craft will have to be flow through them
     * Waypoints will be somewhat near (3-6 Km), all below 12 km in altitude
     * Must be flown in order
   * After waypoints various speed and altitude requirements will need to be met
     * 1-3(TBD) of these pairs, ie at 1-3 Km reach speed of 220-280 m/s
   * After waypoints are flown through, and parameters met, the craft will need to be landed on the main runway. Safely

 ### * _Intermediate Level Orbital Training Contract_ (N)

   * Picks Kerbal Level 2 to 4 from roster
     * Checks for level 2.5 to 4.5
   * Picks Mentor from roster at least 1 level ahead of trainee
   * Mentor and Trainee will have to be in a craft on the pad
   * 3-5 points/ parameter (TBD) will be generated and completed in order
     * They could be;
       * Periapsis (75km+)
       * Inclination 
       * Eccentricity
       * Speed/ Orbital Velocity
       * Circularize at.. (75km +) (Margin of error (in km) calculated by starting trainee level)
   * After all parameters met, the craft will need to be landed on Kerbin. Safely

 ### * _Advanced Level Orbital Training Contract_ (N)

   * Picks Kerbal Level 3 to 4 from roster
     * Checks for level 3 to 4.9
   * Trainee will have to be in a craft on the pad
   * Contract will pick either the Mun or Minmus as target body
     * Determined by trainee level (mun 3.9-4.9) Minmus is everything else 
   * Craft will have to reach a predetermined orbit around the target body, then complete parameters 
     * Mun 40 Km 0-5 degrees inclination
     * Minmus 22 Km 0-5 degrees inclination
   * 3-5 points/ parameter (TBD) will be generated and completed in order
     * They could be;
       * Periapsis (20km+)
       * Inclination 
       * Eccentricity
       * Speed/ Orbital Velocity
       * Circularize at.. (20km +) (Margin of error (in km) calculated by starting trainee level)
   * After all parameters met, the craft will need to be landed on Kerbin. Safely


## **New Mission Profiles For Engineer Training (N)** 

 ### * _Boot camp Contract_ (N)

   * Spawn New Kerbal + training probe on island
   * Contract will also pick a mentor from the roster who will need to be with the recruit, this will necessitate flying 
     said mentor over. 
   * Contract will check that both mentor and recruit are near a specific craft landed at the island runway
     * Basically theres gonna be a waypoint, and both kerbals  the trainee will need to be near it.
   * Trainee and mentor will have to wait around for 30-60 seconds presumably practicing repairs
   * After repaired are complete, the kerbal will need to be landed on the main runway. Safely
     * Yes that means a craft is going to have to come pick them up. 
   * This contract WILL advance the recruit to level 1

 ### * _Entry Level Training Contract_ (N)

   * Spawn training probe somewhere on Kerbin
   * Picks Kerbal Level 0 to 2 from roster
     * Checks for level 0 to 2.9
   * Trainee will have to be flown out to the waypoint and land, then walk over to the "disabled probe"
   * Trainee will have to wait around for 30-60 seconds presumably practicing repairs
   * After repaired are complete, the kerbal will need to be landed on the main runway. Safely

 ### * _Intermediate Level Drill Training Contract_ (N)

   * Spawn training drill base somewhere on Kerbin 
     * Theres gonna be 2-3 points at which the contract will pick from. Should end up be pretty flat.
   * Picks Kerbal Level 2 to 3 from roster
     * Checks for level 2.0 to 3.9
   * Picks Mentor from roster at least 1 level ahead of trainee
   * Trainee and Mentor will have to fly out to the drill base and wait inside for a period of time
     * Time will be somewhere between 2-6 days
     * Not to worry the craft doesnt have to be in focus the whole time
   * After training is complete, the kerbals will need to be landed on the main runway. Safely

 ### * _Advanced Level Orbital Maintenance Training Contract_ (N)

   * Picks Kerbal Level 3 to 4 from roster
     * Checks for level 3 to 4.9
   * Trainee will have to be in a craft on the pad
   * Contract will pick a station orbiting any body in the kerbin system. 
     * Body may have effect on XP gain
     * Yes you will need a station for this. Only requirement is crew capacity
   * Trainee will have to fly out to the station and wait inside for a period of time
     * Time will be somewhere between 10-20 days
     * Not to worry the craft doesnt have to be in focus the whole time
   * After maintenance training is complete, the kerbal will need to be landed on the main runway. Safely


## **New Mission Profiles For Scientist Training (N)**

 ### * _Boot camp Contract_ (N)

   * Spawn New Kerbal + training "station" on island
   * Trainee will need to complete the experiments on the training station
     * Mystery goo, temp... etc.
     * Will not require recovery
   * After science is complete, the kerbal will need to be landed on the main runway. Safely
     * Yes that means a craft is going to have to come pick them up. 
   * This contract WILL advance the recruit to level 1

 ### * _Entry Level Training Contract_ (N)

   * Picks Kerbal Level 0 to 2 from roster
     * Checks for level 0 to 2.9
   * Contract picks a few science experiments (1-3) that need to be completed
     * Uses parts you already have
     * No recovery required
     * Kerbin only
     * On land only
   * After repairs are complete, the kerbal will need to be landed on the main runway. Safely

 ### *_Intermediate Level Science Collection Training Contract_ (N)

   * Spawn training drill base somewhere on Kerbin 
   * Picks Kerbal Level 2 to 3 from roster
     * Checks for level 2.0 to 3.9
   * Picks Mentor from roster at least 1 level ahead of trainee
   * Contract selects 2 experiements to be completed in LKO
     * Uses parts you already have
     * No recovery required
   * Trainee and Mentor will have to be in a craft while experiments are collected
   * After training is complete, the kerbals will need to be landed on the main runway. Safely

 ### * _Advanced Level Orbital Science Training Contract_ (N)

   * Picks Kerbal Level 3 to 4 from roster
     * Checks for level 3 to 4.9
   * Trainee will have to be in a craft on the pad
   * Contract will pick a station orbiting any body in the kerbin system. 
     * Body may have effect on XP gain
     * Yes you will need a station for this. 
     * Station needs a Science Lab
   * Trainee will have to fly out to the station and wait inside for a period of time
     * Time will be somewhere between 20-40 days
     * Not to worry the craft doesnt have to be in focus the whole time
   * After science training is complete, the kerbal will need to be landed on the main runway. Safely


## **Design "Stock" Crafts For Use In Contracts (T)**

 ### * _Light Trainer Aircraft_ (T)
   * For use in pilot bootcamp
 ### * _Mini Science Ground Station_  (R)
   * For use in scientist bootcamp
 ### * _Various Lander Probes_ (R)
   * For use in certain engineer contracts
 ### * _Drill Outpost_ (R)
   * For use in intermediate engineer drill training  

## **Other Stuff**
 ### * _New Docking/ Rendezvous mission profiles for Pilot training_ (TBD)
   * No further information at this time
 ### * _Create New Function For CC To Add Kerbals To Roster_ (TBD)
   * This would be used to make the bootcamp contracts a bit less weird
 ### * _Group Contracts_ (TBD)
   * Contracts with multiple trainees for one mentor. 
   * Less Experience gain, but cheaper?
 ### * _Contract Group For Each Profession_ (TBD)
   * Make Contracts Easier To Find/ Navigate
 ### * _Extraplanetary Contracts_ (TBD)
   * Training For Kerbals Already Out On Missions
   * Eva contracts for kerbals in space
   * Rover or Science contracts for kerbals on extraplanetary bases

### Continue Apologizing For 1.2 



