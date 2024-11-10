## What sprites are currently needed?

We are in the middle of updating all cavalry templates to have variations of all mounts with different types of bardings. Check out the history of the `mounts.txt` file to see which new mount bardings have been updated recently. For example:

> #new secondshape  
> #id "serpent_coral_barding_mount"  
> #command "#copystats 1179"  
> #command "#copyspr 1179"  
> #command "#magicboost 53 -5"  
> #command "#transformation 0"  
> #command "#armor 190"  
> #command "#gcost 30"  
> #command "#rcost 9"  
> #mount  
> #end  

Is the Serpent mount with a Coral Barding. It's copying the vanilla sprite of unit ID 1179 (you can find it in the Inspector by typing the ID directly). You can take that as a base to sprite the barding on it.

To find out which sprites are still placeholders, check the `mounts.txt` file with all of the mount form templates: https://github.com/danieldelpercio/nationgen/blob/master/data/mounts/mounts.txt

You can Ctrl+F and look for "barding", as all new barded mounts will have that word in their id. Any barded mount template you see that is still using a #copyspr tag (like `#command "#copyspr 3647"`) or a path to a png file that is the same as its non-barded equivalent need a sprite done for them. Here's an example:

> #new secondshape  
> #id "leogryph_nightmare_mount"  
> #command "#name 'Leogryph Nightmare'"  
> #command "#spr1 ./graphics/amazon/mounts/nightmare_leogryph.png"  
> #command "#spr2 shift"  

> #new secondshape  
> #id "leogryph_nightmare_leather_barding_mount"  
> #command "#name 'Leogryph Nightmare'"  
> #command "#spr1 ./graphics/amazon/mounts/nightmare_leogryph.png"  
> #command "#spr2 shift"  

