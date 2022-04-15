Predicting endzones in Apex Legends is key to consistent success for both zone and edge teams in **competitive** Apex. Predicting zones in ranked is of little importance and will be discussed below.

At the start of Season 6 the algorithm for how zones pulled was changed by the developers. After that point, many teams stated that predicting zones was too hard, impossible, and started to ditch the strategy entirely. Today some folks in the pro community still think that. However, that is not true, zones can be predicted with greater than 90% accuracy in the current system. Gnaske from the EMEA region predicted with >90% accuracy in a tournament a few months after the zone changes which told me that somebody had figured out a way to predict them with high degrees of success. Since that time other folks have claimed high accuracy for predicting endzones such as Raven, Teq, SeaLion, ZDavis, & myself. I'm sure there are others out there not listed here who can also predict with high accuracy.

Let's lay out some things about rings and zones:
<table class="wikitable" style="text-align: center">

<tbody><tr>
<th>Round</th>
<th>Wait period</th>
<th>Time to close</th>
<th>Damage/tick</th>
<th>Ring Diameter after closing
</th></tr>
<tr>
<td>1</td>
<td>3:00</td>
<td>3:45</td>
<td>2</td>
<td>1000 m
</td></tr>
<tr>
<td>2</td>
<td>2:45</td>
<td>0:45</td>
<td>3</td>
<td>650 m
</td></tr>
<tr>
<td>3</td>
<td>2:15</td>
<td>0:45</td>
<td>10</td>
<td>400 m
</td></tr>
<tr>
<td>4</td>
<td>1:45</td>
<td>0:40</td>
<td>20</td>
<td>200 m
</td></tr>
<tr>
<td>5</td>
<td>1:30</td>
<td>0:40</td>
<td>20</td>
<td>100 m
</td></tr>
<tr>
<td>6</td>
<td>1:00</td>
<td>2:00</td>
<td>25</td>
<td>0.05 m
</td></tr></tbody></table>

Before Ring 1 is shown, there's a minute at the beginning of the game where nothing is shown on the map. Ring 2 information can still be scanned at this time.

From the table, Ring 2 is larger than half of Ring 1 and Ring 3 is larger than half of Ring 2. This means that the center of Ring 1 will never be on the edge of Ring 2 and same thing for Rings 2 to 3. Compare this to the size reductions from 3->4 and 4->5 where each of the consecutive rings are half the size of the previous, meaning that if the next Ring pulls to the absolute edge, the center of the previous ring will be touching the very edge of the next ring. In other words, if it's currently Ring 3, Ring 4 can pull all the way to the edge of Ring 3, touching the outer edge of Ring 3 AND simultaneously touching the center of Ring 3. Visualize the rings in your head as games go on so you can get a sense of the size reductions.