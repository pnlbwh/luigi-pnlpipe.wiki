[hcp_pnl_topup.lsf](https://github.com/pnlbwh/luigi-pnlpipe/blob/0582b5aa3426ed3ec36682c7c9f2e524e1e8fca0/workflows/hcp_pnl_topup.lsf) was originally written for ERIS GPU cluster. But with dwindling hope of the latter's availability, we have transformed the script to work in PNL GPU machines with minimal modification necessary.

This code block already decides between environments in PNL and ERIS:
[hcp_pnl_topup.lsf#L73-L79](https://github.com/pnlbwh/luigi-pnlpipe/blob/0582b5aa3426ed3ec36682c7c9f2e524e1e8fca0/workflows/hcp_pnl_topup.lsf#L73-L79)

However, it could not be run parallelly so far. To achieve this step, we are making use of the `LSB_JOBINDEX` parameter within the script. The idea is that we shall provide this parameter from outside the script so it insinuates LSF/bsub's `LSB_JOBINDEX` value.

```bash
for LSB_JOBINDEX in {1..N/2}
do
  echo $LSB_JOBINDEX
  export LSB_JOBINDEX
  /data/pnl/soft/pnlpipe3/luigi-pnlpipe/workflows/hcp_pnl_topup_goldstein.lsf > /path/to/output/${LSB_JOBINDEX}.txt 2>&1
done
```

A second for-loop can be written with indices `{N/2+1..N}`. That way we can process two cases in parallel. Care needs to be taken so that `N/2+1` is not an odd number like `1`. Because we do not want both jobs to route to the same `CUDA_VISIBLE_DEVICES`. See the script to know how `CUDA_VISIBLE_DEVICES` is related to `LSB_JOBINDEX`.


