# Journal - After FTW - Projects and Portfolio

Looking back at the projects we built during FTW, I can see how each one asked us to take another step. We started by getting a pipeline to work from Bronze to Gold. From there, the challenges grew: more data, more deliberate modeling, stronger quality controls, more integrated tools, and finally a real-world problem to solve. Here they are in the order we worked through them, from the first pipeline to the capstone.

## FTW projects and what each one taught me

1. **[Retail Loyalty Data Pipeline](https://github.com/JoanMaquinano/retail-loyalty-data-pipeline):** The first step was learning to move data through a working Bronze-to-Gold pipeline: ingest it, clean it, and produce something ready for analysis.

2. **[Instacart Dimensional Warehouse](https://github.com/jess-christine/instacart-pipeline):** Taking on a much larger grocery-order dataset made the simple pipeline pattern feel different at scale. I had to think about handling more data while also shaping it into useful analytics-ready tables.

3. **[Chinook Dimensional Warehouse](https://github.com/JoanMaquinano/chinook-dimensional-model):** This was where I got more deliberate about modeling: instead of treating the output as one table, I worked with multiple related fact and dimension tables designed to answer different questions.

4. **[OULAD Data Pipeline](https://github.com/catweyine/OULAD-Pipeline):** Working with the Open University Learning Analytics Dataset made the quality checks feel like part of the pipeline, not an afterthought. We added gates as data moved through Bronze, Silver, and Gold so each stage had to earn trust before the next one.

5. **[NYC Mobility Data Pipeline](https://github.com/hyenalouise/nyc-mobility-pipeline):** This group project brought the pipeline pieces together across taxi, weather, and zone data, with validation gates, incremental processing, and analytics outputs. It pushed me to think beyond Gold toward a Platinum layer, and to explore when tools such as dbt and Great Expectations could help. My [portfolio version of the NYC Mobility pipeline](https://github.com/JoanMaquinano/NYC-Mobility) is also available.

6. **[Project AHON - Data Engineering Capstone](https://github.com/Project-AHON/AHON-Pipeline):** This was the culmination: start by identifying a real problem, then bring data together to help answer it. AHON focused on earthquake risk and preparedness in the Philippines, turning a broad need into a data product intended to support better decisions.

## Reflection

Seeing the projects together makes me proud of how far the work progressed. At first, success meant getting data through the layers. By the end, I was thinking about whether the model fit the question, how to prove the data was trustworthy, and what decision the finished product could support. I still have a lot to learn, but I now understand that a good pipeline is not the goal by itself; it is one part of solving a problem with data.
