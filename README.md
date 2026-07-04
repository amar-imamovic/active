# Hack The Box - Easy - Active


## How many SMB shares are shared by the target?

- Answer: 7

## What is the name of the share that allows anonymous read access?

- Answer: Replication

## Which file has encrypted account credentials in it?

- Answer: Groups.xml

## What is the decrpyted password for the SVC_TGS account?

edBSHOwhZLTjt/QS9FeIcJ83mjWA98gw9guKOhJOdcqh+ZGMeXOsQbCpZ3xUjTLfCuNH8pG5aSVYdYw/NglVmQ

- Command: gpp-decrypt edBSHOwhZLTjt/QS9FeIcJ83mjWA98gw9guKOhJOdcqh+ZGMeXOsQbCpZ3xUjTLfCuNH8pG5aSVYdYw/NglVmQ

SVC_TGS : GPPstillStandingStrong2k18

- Answer: GPPstillStandingStrong2k18

## Which service account on Active is vulnerable to Kerberoasting?

- Answer: Administrator

## What is the plaintext password for the administrator account?

- Answer: Ticketmaster1968

## Root Flag

- Answer: 8a6bf5192fdd5cb58dc68f878a0b23da