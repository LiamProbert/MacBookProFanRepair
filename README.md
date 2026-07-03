# MacBook Pro Fan Repair

A hardware repair on a MacBook Pro (Early 2015, 13-inch) that had developed a grinding/clicking noise. Diagnosed as a seized CPU fan causing dangerously high temperatures. The repair involved replacing the fan, cleaning off old thermal paste, and reapplying fresh compound.

## Machine Details

| Component | Details |
|-----------|---------|
| Model | MacBook Pro Early 2015, 13-inch |
| Model Identifier | MacBookPro12,1 (A1502) |
| CPU | Intel Core i5 (Dual Core) |
| Storage | SSD |
| OS (at time of diagnosis) | Linux Mint |

## Diagnosing the Problem

So my MacBook Pro (Early 2015, 13 inch) started making this horrible grinding and clicking noise out of nowhere.

My first concern was that the hard drive was failing, so the next step for me was to investigate and determine the true cause of the noise.

The first thing I did was run `smartctl` on my Linux Mint install against the drive `/dev/sda` to get a report of my drive's health. It turned out that my drive was an SSD, which made it clear that the clicking was coming from another component because SSDs don't have moving mechanical parts.

Next I installed `lm-sensors` and ran `sensors` to check temperatures and fan speeds, and `watch -n 2 sensors` to see the live output. That's when I found the real problem:

| Reading | Value |
|---------|-------|
| Right Side Fan | 0 RPM (minimum should be 1299 RPM) |
| CPU Core 0 | +99.0°C |
| CPU Core 1 | +95.0°C |
| Package Temp | +98.0°C |

The fan was dead. Completely seized. It had been trying to spin, making that horrible noise, and then gave up entirely. Without a working fan the CPU had nowhere to dump its heat and was sitting right at the edge of its 105°C thermal limit. I shut it down immediately.

I identified my machine as MacBookPro12,1 which corresponds to the A1502 model. I searched for a replacement fan on Amazon, specifically "CPU Cooling Fan Replacement for MacBook Pro Retina 13 inch A1502 Early 2015". I confirmed it matched my exact model and ordered it for about £12. While I waited for the part I used my dad's laptop to get by.

## Parts and Tools

### Replacement Parts

| Item | Details |
|------|---------|
| Fan | CPU Cooling Fan Replacement for MacBook Pro Retina 13" A1502 (Early 2015) |
| Thermal Paste | Arctic MX-6 |
| Cleaning | 99.9% Isopropyl Alcohol, microfibre cloth |

### Tools Used

| Tool | Purpose |
|------|---------|
| P5 Pentalobe screwdriver | Back case screws |
| T5 Torx screwdriver | Fan screw |
| Plastic spudger | Disconnecting battery connector |
| Tweezers / prying tools | General disassembly |

## The Repair

When the fan arrived I gathered everything I needed. My repair kit came with a T5 Torx screwdriver (for the fan screws), a P5 Pentalobe screwdriver (for the back case), plastic spudgers, tweezers and some prying tools.

Before opening the machine I made sure to shut the MacBook down completely, unplug the charger, and touch something metal to discharge any static before handling components.

### Disconnecting the Battery

The most important safety step once inside is disconnecting the battery before touching anything on the motherboard. This stops any live current running through the machine while you're working on it.

I used the P5 Pentalobe to remove the back case screws. Next I disconnected the battery connector — this was probably one of the trickier parts of the whole repair. It's a small rectangular plug that needs to come straight up.

I tried using my fingernails to pull it up but it was stuck, so I opted to use the plastic spudger that came with the Amazon kit, but that started to break the more force I used. Eventually I managed to make enough space between the battery and the connector to get a good enough grip and it came out.

### Removing the Fan

This is where things got interesting. The fan is held down by one screw and I could not for the life of me figure out what type it was. I tried Phillips heads, various Torx sizes from T1 all the way up to T5, and nothing would grip properly.

Eventually I lifted/pivoted the whole heatsink assembly out the way without fully removing the screw. This gave me just enough room to get the fan out and replace it.

### Thermal Paste

When the heatsink came off of the CPU I noticed that the old thermal paste was dried out and cracked. It was at this point after some research that I realised I didn't have everything I needed yet. I went back on Amazon and ordered Arctic MX-6 thermal paste and 99.9% isopropyl alcohol, and both arrived the next day.

Once they arrived I unscrewed the back again, cleaned the dried out paste off the CPU with the alcohol using a microfibre cloth to prevent scraping or any sort of damage. After this I let it dry before coming back to it and applying a pea-sized dot of thermal paste back onto the processor, then placing the heatsink back on top and screwing it in.

### First Boot - Fan Still at 0 RPM

After this I screwed everything back in — or so I thought — and ran `sensors` again. The first attempt showed the fan at 0 RPM still. Had to open it back up to track down the fan cable connector which wasn't fully seated. After reloading the `applesmc` driver with:

```bash
sudo modprobe -r applesmc && sudo modprobe applesmc
```

The fan kicked in properly and we were up and running.

## Results

| Reading | Before | After |
|---------|--------|-------|
| Fan Speed | 0 RPM | 1301–1305 RPM |
| CPU Temps (idle) | 95–99°C | 55–65°C |
| Grinding Noise | Yes | No |
| Thermal Throttling | Yes | No |

Normal idle temps for this MacBook are 40–60°C, so sitting at 55–65°C is spot on. A massive improvement from the 99°C.
