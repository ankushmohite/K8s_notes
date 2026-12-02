
# AWS Application Request Flow.


In my project, we used AWS ECS Fargate to deploy and run our application containers.

Our ECS and RDS are deployed in private subnets, and the Load Balancer is deployed in public subnets.
We use security groups to control communication between the Load Balancer, ECS and RDS.

When a user accesses our website, the request first goes to Route 53. So, Route 53 forwards this request to CloudFront.

CloudFront checks whether the requested content is available in the cache. If the content is available, then CloudFront returns it directly to the user.
If the content is not available in the cache, CloudFront forwards the request to the Application Load Balancer.

Then, ALB forwards the request to ECS.

ECS processes the request and sends the response back to the user through the Load Balancer.

User --> Route 53 --> CloudFront --> AWS WAF --> Application Load Balancer --> ECS Fargate --> Response returns to user.
