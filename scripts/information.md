Bronze Bucket Name - yt-data-pipeline-bronze-ap-south-1-dev-uv
Silver Bucket Name - yt-data-pipeline-silver-ap-south-1-dev-uv
Gold Bucket Name -  yt-data-pipeline-gold-ap-south-1-dev-uv

Script Bucket - yt-data-pipeline-script-ap-south-1-dev-uv

SNS ARN - arn:aws:sns:ap-south-1:066897504366:yt-data-pipeline-alerts-dev:88feddca-0c22-40d1-9c92-fb13e9fb5a05

Glue Bronze - yt_pipeline_bronze_dev
Glue Silver - yt_pipeline_silver_dev
Glue Gold -  yt_pipeline_gold_dev


--bronze_database yt_pipeline_bronze_dev
--bronze_table raw_statistics
--silver_bucket yt-data-pipeline-silver-ap-south-1-dev
--silver_database yt_pipeline_silver_dev
--silver_table clean_statistics

--silver_database yt_pipeline_silver_dev
--gold_bucket yt-data-pipeline-gold-ap-south-1-dev-uv
--gold_database yt_pipeline_gold_dev

s3 bucket: yt-data-pipeline-glue-athena-query-result-uv