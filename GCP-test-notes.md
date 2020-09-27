### GCP plans

Working with the `sratools` programs is a nightmare. Although a recent update has once again broken functionality of our kmunity scripts, the new support for GCP and AWS may lead to a much better workflow in the future. The benefits of working with a cloud provider is that the data does not need to be transferred/downloaded onto our local server or cluster to do the computing. Instead, since the data is already hosted on GCP, we can simply transfer sra files for free to our cloud disk. Computing power is then needed to (1) convert sra to fastq (this is still quite slow but can be multithreaded), (2) count and analyze kmers. 

This could be done very cheaply and even super fast: for example, by running 100 tiny instances in parallel.

The downside of moving `kmunity` to be cloud-based is that it requires users to setup cloud credentials, which is an enormous barrier to entry. Ideally the code can be written so that it still runs the same and uses the same syntax, but just runs faster if you are on a GCP or AWS console. If not, we could support a --cloud flag.


An initial test on GCP single tiny instance:
```bash
# this finished in ~1 minute
prefetch SRR7811753 -p -O test -X 200G
2020-09-27T20:03:24 prefetch.2.10.8: 1) Downloading 'SRR7811753'...
2020-09-27T20:03:24 prefetch.2.10.8:  Downloading via HTTPS...
|-------------------------------------------------- 100%   
2020-09-27T20:04:27 prefetch.2.10.8:  HTTPS download succeed
2020-09-27T20:05:11 prefetch.2.10.8:  'SRR7811753' is valid
2020-09-27T20:05:11 prefetch.2.10.8: 1) 'SRR7811753' was downloaded successfully
2020-09-27T20:05:11 prefetch.2.10.8: 'SRR7811753' has 0 unresolved dependencies
```

```bash
# this took about 20 minutes
fasterq-dump SRR7811753 -O test -t test
```

```bash
# this took about n minutes

```


```bash

```


--------------------------------------------------

```bash
# started gcp instance with 500Gb disk for tmp files. Need to format and mount disk.
# instructions: https://www.cloudbooklet.com/attach-and-mount-disks-to-vm-instance-in-google-cloud/
sudo mkfs.ext4 -m 0 -F -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/DEVICE_ID
sudo mkdir -p /scratch/
sudo mount -o discard,defaults /dev/sdb /scratch
sudo chmod a+w /scratch/
```

### Actually setting up a SSD may be much faster than HD  
https://github.com/ncbi/sra-tools/issues/268#issuecomment-575071886

