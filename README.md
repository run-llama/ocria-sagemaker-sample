# OCRia Document Parsing on Amazon SageMaker AI: sample notebook

This repository has one notebook, [`ocria-document-parsing.ipynb`](ocria-document-parsing.ipynb). It shows how to
use the **OCRia Document Parsing** model package from AWS Marketplace.

The notebook does these steps:

1. Creates a SageMaker model from the Marketplace model package.
2. Deploys an asynchronous endpoint on one GPU instance.
3. Parses `fw9.pdf` (IRS Form W-9, a public form of 6 pages) and shows the Markdown and the parsed elements.
4. Deletes the endpoint, the model and the bucket.

## Before you start

- Subscribe to the product in AWS Marketplace:
  [OCRia Document Parsing for Amazon SageMaker AI](https://aws.amazon.com/marketplace/pp/prodview-cupst62tgxj2q).
- Use an IAM role that SageMaker can assume. A SageMaker execution role with `AmazonSageMakerFullAccess` works.
- Check your endpoint quota for one of these instance types: `ml.g7e.2xlarge`, `ml.g7e.4xlarge`, `ml.g6e.2xlarge`,
  `ml.g6e.4xlarge`, `ml.g6e.8xlarge`.

## How to run it

Set these three values. Use environment variables, or write the values into the first code cell.

| Variable | Format |
|---|---|
| `AWS_REGION` | `<region>`, for example `us-east-1` |
| `OCRIA_MODEL_PACKAGE_ARN` | `arn:aws:sagemaker:<region>:<marketplace account id>:model-package/<package name>` |
| `OCRIA_ROLE_ARN` | `arn:aws:iam::<your account id>:role/<role name>` |

Copy the model package ARN from the product's launch page in AWS Marketplace: **Manage subscriptions**,
**Configure**, then **AWS command line interface (CLI)**. Each region has its own ARN.

Then open the notebook in SageMaker Studio, a SageMaker notebook instance or Jupyter (with `boto3` installed) and
run the cells from top to bottom.

The notebook takes about 20 minutes. The endpoint costs money until you run the last cell.

## The request

| Part | Value |
|---|---|
| `InputLocation` | The S3 location of the document (PDF, PNG, JPEG or TIFF) |
| `ContentType` | `application/octet-stream` |
| `CustomAttributes` | `filename=<name>.<extension>` |

The result is one JSON object for each document, with Markdown, plain text and the parsed elements of each page.

## Support

support@llamaindex.ai
