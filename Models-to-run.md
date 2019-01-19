### Lang model

* nh=300
* nh=600
* nh=1200
* nh=2000

* bptt=150
* bptt=350
* bptt=990

* em=150
* em=300



- [ ] bptt=150 nh=300 em=150

- [ ] bptt=350 nh=300 em=150
- [ ] bptt=150 nh=600 em=150
- [x] bptt=150 nh=300 em=300, BW (5_em_sz_300_nh_300)

- [ ] bptt=150 nh=1200 em=150
- [x] bptt=350 nh=300 em=150, BW (5_baseline)
- [x] bptt=900 nh=300 em=150, BW (5_baseline__)
- [ ] bptt=150 nh=2000 em=150

- [ ] bptt=900 nh=2000 em=300 (bs=16)
- [ ] bptt=350 nh=1200 em=300

### Classification

#### Location
- [x] without pretraining bptt=990, nh=300, em=150, FW
- [ ] without pretraining bptt=990, nh=600, em=300, FW
- [x] without pretraining bptt=990, nh=300, em=150, BW
- [ ] without pretraining bptt=990, nh=600, em=300, BW

#### Level (categorical)

- [x] without pretraining bptt=990, nh=300, em=150, FW
- [ ] without pretraining bptt=990, nh=600, em=300, FW
- [x] without pretraining bptt=990, nh=300, em=150, BW
- [ ] without pretraining bptt=990, nh=600, em=300, BW

#### Level (binary: trace/debug/info vs warn/error/fatal)

- [x] without pretraining bptt=990, nh=300, em=150, FW
- [ ] without pretraining bptt=990, nh=600, em=300, FW
- [x] without pretraining bptt=990, nh=300, em=150, BW
- [ ] without pretraining bptt=990, nh=600, em=300, BW