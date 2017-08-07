* individual tools instantiate the Manager (from mawslib.manager), normally as mgr
* Manager has it's own methods for getting/setting parameters, expanding templates, etc.
* Manager has sub-objects for ec2, sdb, cfn, route53, etc., each of which has it's own methods