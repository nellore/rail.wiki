Rail-RNA has a "cloud" mode whereby, given a manifest and command-line options, it will run on the [AWS Elastic MapReduce] service.  If you haven't already, read up on these AWS services:

* [Simple Storage Service (S3)](http://aws.amazon.com/s3/)
* [Elastic Compute Cloud (EC2)](http://aws.amazon.com/ec2/)
* [Elastic MapReduce (EMR)](http://aws.amazon.com/elasticmapreduce/)

For an Elastic MapReduce job to work, a few things have to be in place:

* You have to have the right tools installed on the computer from which you are initiating the job
* Your manifest file has to be well-formed and the URLs have to exist and contain well formed data
* A proper Myrna-style reference archive has to exist somewhere on S3, and you have to be able to read it

Install elastic-mapreduce tools
===============================

* Download latest version of the [Ruby client](http://aws.amazon.com/developertools/Elastic-MapReduce/2264)
* Follow the [install instructions](http://docs.aws.amazon.com/ElasticMapReduce/latest/DeveloperGuide/emr-cli-install.html) including the setup of `credentials.json`
* Put the directory with the `elastic-mapreduce` script in your `PATH` 

[AWS Elastic MapReduce]: http://aws.amazon.com/elasticmapreduce/

Make a manifest file
====================

* See [Myrna manual](http://bowtie-bio.sourceforge.net/myrna/manual.shtml#labeled-manifest-files) for details.

