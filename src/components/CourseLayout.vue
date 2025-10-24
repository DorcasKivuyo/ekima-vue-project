<template>
  <div class="course-container">
    
    <section class="lesson-main">
        
        <div class="header-info">
            <p class="breadcrumb">Chemistry > Form Three</p>
            <h1>Volumetric Analysis</h1>
        </div>

        <div class="video-player">
            <iframe width="560" height="315"
            id="fyorIthEisA?si=p7t_giXc-l-h9Sq4"
            src="https://www.youtube.com/embed/fyorIthEisA?si=p7t_giXc-l-h9Sq4"
            title="YouTube video player"
            frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
            referrerpolicy="strict-origin-when-cross-origin"
            allowfullscreen
            ></iframe>

        </div>

        <div class="topic-info">
            <h2>About this topic</h2>
            <p>Volumetric analysis is a quantitative analysis technique involving the measurement of different solutions. These solutions are made to react completely and the completion of the reaction is indicated by certain substances called indicators. </p>

            </div>
        <div class="lesson-resources">
            
            <h2>Read Notes</h2>

<TheNoteAccordion title="📓
Concept of Volumetric Analysis">
    <p>Volumetric analysis is a quantitative chemical analysis method primarily done through titration.
The main concept is to determine the unknown concentration of a substance (analyte) by measuring the exact volume of a solution of known concentration (titrant) required to react with it completely.
</p>
</TheNoteAccordion>

<TheNoteAccordion title="📓
Standard Volumetric Analysis">
    <p>Standard volumetric analysis (or titrimetric analysis) is a quantitative chemical method used to determine the unknown concentration of a substance (analyte) by measuring the exact volume of a standard solution (titrant) required to react with it completely.
The process, called titration, involves: adding the titrant from a burette, stopping the addition at the endpoint determined by indicator and finally use the measured volume of the titrant and other values neede for stochiometry to calculate concentration of the unknown analyte</p>
</TheNoteAccordion>

<TheNoteAccordion title="📓
Standard Solutions">
    <p>A standard solution is a chemical solution where the concentration of a dissolved solute is precisely and accurately known.t acts as a reference (titrant) in techniques like titration to determine the unknown concentration of another solution (analyte) made by dissolving an accurately weighed mass of a very pure, stable chemical (a primary standard) into a specific, precise volume of solvent in a volumetric flask.
</p>
</TheNoteAccordion>

<TheNoteAccordion title="📓
Titrations">
    <p>Titration is a quantitative analytical technique used to determine the unknown concentration of a substance (analyte) achieved by gradually adding a titrant to the analyte until the chemical reaction between them is complete.The completion point, called the end point, is typically signaled by a sharp change in color using an added indicator.</p>
</TheNoteAccordion>

<TheNoteAccordion title="📓
Determination of properties of Chemical Substances">
    <p>The determination of properties of chemical substances is the process of characterizing matter by measuring its physical and studying its chemical attributes.Scientists use these determined properties to identify unknown substances, predict how they will behave, and control their use in various applications
</p>
</TheNoteAccordion>

<TheNoteAccordion title="📓
Challenges in Volumetric Analysis">
<p><li>Purity of Primary Standard: Impurities in primary standards lead to inaccurate known concentrations.</li>
<li>Accurate Weighing: Errors in weighing a primary standard directly affect the standard solution's concentration.</li>
<li>Accurate Volume Measurement: Inaccurate use of volumetric flasks introduces errors in the final solution volume.</li>
</p>

</TheNoteAccordion>
            
        </div>
    </section>
    
    <aside class="course-sidebar">
        
        <div class="progress-box">
            <h4>Your progress %</h4>
            <div class="progress-markers">...</div>
        </div>

        <div class="other-topics">
            <h2>Other Topics</h2>

            <div class="topic-item">
    <img src="../assets/ionic.png" alt="Icon" class="topic-icon">
    
    <div class="topic-text-content"> 
        <p class="topic-title">Ionic Theory</p>
        <p class="topic-explanation">To account for the nature of ionic compounds.</p>
        <p class="topic-views">6.5K views</p>
    </div>
</div>

            <div class="topic-item">
                <img src="../assets/electrolysis.png" alt="Icon" class="topic-icon">
    
    <div class="topic-text-content">
                <p class="topic-title">Electrolysis</p>
                  <p class="topic-explanation">Defined as a redox reaction.</p>
                <p class="topic-views">2.0K views</p>
            </div>
            </div>

             <div class="topic-item">
                <img src="../assets/chemical.png" alt="Icon" class="topic-icon">
    
    <div class="topic-text-content">
                <p class="topic-title">Chemical Reactions</p>
                  <p class="topic-explanation">Atoms rearrange forming new substances.</p>
                <p class="topic-views">7.1K views</p>
            </div>
             </div>

            <div class="topic-item">
                <img src="../assets/equilibrium.png" alt="Icon" class="topic-icon">
    
    <div class="topic-text-content">
                <p class="topic-title">Equilibrium Reactions</p>
                <p class="topic-explanation">Reaction proceeds both ways equally.</p>
                <p class="topic-views">3.8K views</p>
            </div>
            </div>

            <div class="topic-item">
                <img src="../assets/extraction.png" alt="Icon" class="topic-icon">
    
    <div class="topic-text-content">
                <p class="topic-title">Extraction of Metals</p>
                <p class="topic-explanation">Converting mineral into usable metal.</p>
                <p class="topic-views">1.1K views</p>
            </div>
        </div>

            <div class="topic-item">
                <img src="../assets/compound.png" alt="Icon" class="topic-icon">
    
    <div class="topic-text-content">
                <p class="topic-title">Compounds of Metals</p>
                <p class="topic-explanation">Metals bond with nonmetals ionically.</p>
                <p class="topic-views">1K views</p>
            </div>
        </div>
            </div>
    </aside>

  </div>
</template>

<script setup>
import TheNoteAccordion from './TheNoteAccordion.vue';
</script>

<style scoped>
.course-container{
    display: flex;
    max-width: 1200px;
    margin: 2rem auto;
    padding: 0 1rem;
}
.lesson-main{
    flex-grow: 1;
    padding-right: 30px;
}
.course-sidebar{
    width: 300px;
    flex-shrink: 0;
    padding-left: 30px;
    border-left: 1px solid #ddd;
}
.header-info h1{
    font-size: 1.8rem;
    margin-top: 5px;
}
.breadcrumb{
    font-size: 0.8rem;
    color: #666;
}
.video-player{
    background-color: #000;
    height: 400px;
    width: 100%;
    margin: 15px 0;
    display: grid;
    place-items: center;
    color: white;
}
.topic-info h2{
    color: #333;
    margin-top: 2rem;
    margin-bottom: 0.5rem;
}
.lesson-resources{
    margin-top: 30px;
}
.lesson-resources h2{
    font-size: 1.2rem;
    color: #444;
    border-bottom: 2px solid #007bff;
    padding-bottom: 5px;
    margin-bottom: 15px;
}
.resource-button{
    width: 100%;
    padding: 10px 15px;
    text-align: center;
    border: 1px solid #ddd;
    cursor: pointer;
    font-weight: bold;
    margin-bottom: 10px;
}
.resource-button.active{
    background-color: #007bff;
    color: white;
    border-color: #007bff;
}
.note-link{
    color: #007bff;
    cursor: pointer;
    padding: 5px 0;
}
.progress-box{
    padding: 15px;
    background-color: #fff;
    border: 1px solid #ddd;
    border-radius: 5px;
    text-align: center;
    margin-bottom: 25px;
}
.progress-makers{
    height: 20px;
    background-color: #eee;
}
.others-topics h2{
    margin-bottom: 15px;
    color: #333;
}
.topic-item{
    display: flex;
    align-items: flex-start;
    gap: 15px;
    padding: 10px 0;
    border-bottom: 1px dashed #eee;
    cursor: pointer;
}
.topic-icon{
    width: 60px;
    height: 60px;
    object-fit: contain;
    flex-shrink: 0;
    transition: transform 0.3s ease;
}
.topic-text-content{
    flex-grow: 1;
    text-align: left;
}
.topic-title, .topic-explanation, .topic-views{
    margin: 2px 0;
}
.topic-title{
    font-weight: bold;
    margin: 0;
}
.topic-explanation{
    font-size: 0.9rem;
    color: #666;
    margin: 2px 0;
}
.topic-views{
    font-size: 0.8rem;
    color: #999;
    margin: 0;
}
.topic-item:hover .topic-icon {
    transform: scale(1.2); 
}

</style>