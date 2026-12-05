---
permalink: /
title: "About Me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---
Driven by a commitment to public service and intellectual curiosity, my work 
lies at the intersection of data science, data engineering, and public policy. 
At the City of Chicago’s Civilian Office of Police Accountability (COPA), my work 
encompasses the development of cloud-based data infrastructure, automated data pipelines, 
and the application of computer vision and traditional machine learning to 
identify patterns and practices of police misconduct, inform evidence-based policy recommendations, 
and advance transparency and accountability.

Broadly, my interests include real-time data analysis and geospatial intelligence to understand how institutions exercise authority, interact with civilian populations, and operate within legal and policy frameworks. I am particularly motivated by the potential of technology to advance institutional accountability, inform public policy, and promote the protection of civilian populations.

I hold a Masters in Public Policy with Data Science Specialty from the University of Chicago Harris School of Public Policy. During my time at Harris, I completed courses in Statistics and Program Evaluation, Python Programming, Linear Algebra, Machine Learning, including Advanced Computer Vision and Deep Learning and NLP, Data Engineering and Cloud Computing and Engineering. 

<h2 class="projects-heading">Selected Projects</h2>

<div class="project-grid">

        <!-- Project 1: Deforestation Detection -->

        <a class="project-card"
           href="https://github.com/ssegovba/identifying-deforestation/blob/main/segmentation/README.md"
           target="_blank"
           rel="noopener noreferrer">

            <div class="project-image">
                <img src="{{ '/images/projects/deforestation.jpg' | relative_url }}"
                     alt="Amazon rainforest deforestation">
            </div>

            <div class="project-content">

                <span class="project-category">
                    Computer Vision &amp; Deep Learning
                </span>

                <h3>Amazon Rainforest Deforestation Detection</h3>

                <p>
                    Trained a custom U-Net semantic segmentation
                    model to identify deforestation in satellite
                    imagery, achieving 75% training accuracy.
                    Designed an AWS SageMaker MLOps pipeline for
                    model deployment and updates.
                </p>

                <div class="project-tags">
                    <span>U-Net</span>
                    <span>MLOps</span>
                    <span>Semantic Segmentation</span>
                </div>

            </div>
        </a>


    <!-- Project 2: News Sentiment Analysis -->

    <a class="project-card"
       href="https://github.com/martinke11/News-Sentiment-Analysis/tree/main"
       target="_blank"
       rel="noopener noreferrer">

        <div class="project-image">
            <img src="{{ '/images/projects/news-sentiment.jpg' | relative_url }}"
                 alt="News media sentiment analysis">
        </div>

        <div class="project-content">

            <span class="project-category">
                Natural Language Processing
            </span>

            <h3>News Media Sentiment Analysis</h3>

            <p>
                Developed an automated data collection pipeline
                and interactive dashboard to analyze subjectivity
                and language patterns across thousands of U.S.
                news headlines related to Israel, Hamas, and
                Palestine.
            </p>

            <div class="project-tags">
                <span>Python</span>
                <span>NewsAPI</span>
                <span>Shiny</span>
                <span>Plotly</span>
                <span>NLP</span>
            </div>

        </div>
    </a>


    <!-- Project 3: Satellite Imagery Analysis -->

    <div class="project-card">

        <div class="project-image">
            <img src="{{ '/images/projects/ndvi.jpg' | relative_url }}"
                 alt="Landsat NDVI satellite imagery">
        </div>

        <div class="project-content">

            <span class="project-category">
                Cloud Engineering &amp; Big Data
            </span>

            <h3>Cloud-Based Satellite Imagery Analysis</h3>

            <p>
                Engineered an automated, distributed data pipeline
                for Landsat satellite imagery ingestion, parallel
                processing, and NDVI analysis. Orchestrated
                cloud-based workflows using AWS Step Functions
                and Apache Spark on EMR.
            </p>

            <div class="project-tags">
                <span>AWS</span>
                <span>PySpark</span>
                <span>Parquet</span>
                <span>GeoJSON</span>
            </div>

        </div>
        
    </div>
    
    <!-- Project 4: Metropolitan Museum of Art -->

    <a class="project-card"
       href="https://github.com/martinke11/DEP-Final-Project/tree/main"
       target="_blank"
       rel="noopener noreferrer">

        <div class="project-image">
            <img src="{{ '/images/projects/met-museum.jpg' | relative_url }}"
                 alt="Metropolitan Museum of Art">
        </div>

        <div class="project-content">

            <span class="project-category">
                Data Engineering
            </span>

            <h3>Metropolitan Museum of Art Database</h3>

            <p>
                Designed and implemented a relational database
                schema to organize over 500,000 artwork records,
                improving data accessibility, integrity, and
                analytical capabilities.
            </p>

            <div class="project-tags">
                <span>MySQL</span>
                <span>SQL</span>
                <span>RDBMS</span>
                <span>Data Modeling</span>
            </div>

        </div>
    </a>

</div>
