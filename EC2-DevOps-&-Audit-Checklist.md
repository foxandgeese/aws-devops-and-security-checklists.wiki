Login to AWS console for each AWS account:

- [ ] Go to EC2 for each region in the account. Check instances, AMIs, Snapshots. Do you only see items in the regions you operate?

Click "Instances."  

- [ ] Do you need all of the running instances?
- [ ] Do you need all of the stopped instances? (Terminate them if not, as even when not running they still hold volumes in use that costs money.)

Click "reserved instances."

- [ ] Do you have reserved instance coverage for all long-running instances?
- [ ] Have you created a calendar event on reserved instance expiration?

Click "AMIs."

- [ ] Do you have AMIs for all key EC2s?
- [ ] Do you need all of the listed AMIs? (Old ones cost money and are security threat vectors.)

Click "snapshots."

- [ ] Do you need all of these snapshots? (Old snapshots introduce threat vectors and their storage costs money.)

Click "elastic IPs."

- [ ] Are all elastic IPs allocated? (Those that aren't cost money.)



