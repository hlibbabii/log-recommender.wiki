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
- [x] bptt=150 nh=300 em=300

- [ ] bptt=150 nh=1200 em=150
- [x] bptt=350 nh=300 em=150
- [x] bptt=900 nh=300 em=150
- [ ] bptt=150 nh=2000 em=150

- [ ] bptt=900 nh=2000 em=300 (bs=16)
- [ ] bptt=350 nh=1200 em=300

### Classification

#### Location
- [ ] without pretraining bptt=990, nh=300, em=150
- [ ] without pretraining bptt=990, nh=600, em=300

#### Level (categorical)

- [ ] without pretraining bptt=990, nh=300, em=150
- [ ] without pretraining bptt=990, nh=600, em=300

#### Level (binary: trace/debug/info vs warn/error/fatal)

- [ ] without pretraining bptt=990, nh=300, em=150
- [ ] without pretraining bptt=990, nh=600, em=300