<style>
* {
    box-sizing: border-box;
}

.column {
    float: left;
    width: 33.33%;
    padding: 5px;
}

/* Clearfix (clear floats) */
.row::after {
    content: "";
    clear: both;
    display: table;
}

/* Responsive layout - makes the three columns stack on top of each other instead of next to each other */
@media screen and (max-width: 500px) {
    .column {
        width: 100%;
    }
}
</style>


<div class="row">

  <div class="column">
    <a href="http://www.dtu.dk/english">
	<img src="http://www.dtu.dk/english/-/media/DTU-endk/About%20DTU/PRESS_ROOM/DTU-3" " 
		width="60px" 
		align="middle"
		alt="Denmark Technical University">
	</a>
	&nbsp; &nbsp; Technical University of Denmark
  </div>
  
  <div class="column">
    <div style="text-align: right">
	Cognitive Systems  &nbsp; &nbsp;
	<a href="http://www.compute.dtu.dk/english/research/Cogsys">
	<img src="http://www.compute.dtu.dk/english/-/media/Institutter/Compute/forskning/Kognitive/nycslogo_purple.ashx?h=128&la=da&mw=460&w=128" 
		width="60px" 
		align="middle"
		alt="Cognitive Systems">
	</a>
  </div>
</div>
