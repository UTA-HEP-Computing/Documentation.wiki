##Install Procedure
1. Download source
	http://www.adaptivecomputing.com/support/download-center/torque-download/
2. Install dependencies ( on all nodes! )
	1. nvidia driver
	2. cuda
	3. hwloc + hwloc development files

3. Untar and configure ( on server node! )
    ```bash
    tar -xzvf ./torque-tar-file
    cd ./torque-dir
    ./configure --enable-nvidia-gpus --with-nvml-lib=/usr/local/cuda/lib64/stubs/ --with-nvml-include=/usr/local/cuda/include/ --enable-docs --enable-syslog
    ```
4. Build ( on server node!  )
    ```bash
    make clean
    make -j X # where X is the number of CPUs to use
    make install
    make packages
    sh ./torque_setup root
    ps aux | grep 'pbs_server' | awk '{print $2}' | xargs kill
    cp contrib/systemd/pbs_mom.service /etc/systemd/system/
    cp contrib/systemd/pbs_server.service /etc/systemd/system/
    cp contrib/systemd/pbs_sched.service /etc/systemd/system/
    cp contrib/systemd/trqauthd.service /etc/systemd/system/
    ```

5. Copy packages to a shared location among all nodes ( or scp to each node )
    ```bash
    cp torque-package-mom-linux-x86_64.sh /some_dir
    cp torque-package-clients-linux-x86_64.sh /some_dir
    cp contrib/systemd/pbs_mom.service /some_dir
    cp contrib/systemd/trqauthd.service /some_dir
    ```

6. Install on compute nodes
    ```bash
    sh torque-package-mom-linux-x86_64.sh --install
    sh torque-package-clients-linux-x86_64.sh --install
    cp /some_dir/pbs_mom.service /etc/systemd/system
    cp /some_dir/trqauthd.service /etc/systemd/system
    ```

7. Update systemd and ldconfig ( on all nodes! )
    ```bash
    systemctl daemon-reload
    ldconfig
    ```

8. Start services ( do not enable sched or server on compute nodes )
    ```bash
    systemctl enable --now pbs_server.service
    systemctl enable --now pbs_sched.service
    systemctl enable --now pbs_mom.service
    systemctl enable --now trqauthd.service
    ```

9. Check for errors!
    ```bash
    journalctl -xe
    # errors regarding GPUs are expected, look for startup errors
    ```

10. Build queues ( on server node! )
    ```bash
    cat /resources/torque.config | qmgr
    ```

11. Test!
    ```bash
    # submission must be done from a directory that the executing user has write access to
    # generally, it's a good idea to have a directory dedicated to storing all the job output files
    cd /home/wghilliard/pbs_jobs
    
    # test one
    sudo -u wghilliard qsub -q cpu_queue /home/wghilliard/torque_stress_test.sh 
    # test array submission, torque 6.1.0 only allows 300 jobs per submission
    sudo -u wghilliard qsub -q cpu_queue -t 1-1000 /home/wghilliard/torque_stress_test.sh 
    # test N # of submissions
    export N=301
    for i in $(seq 1 $N); do sudo -u wghilliard qsub -q cpu_queue /home/wghilliard/torque_stress_test.sh; done
    ```

---

##Important commands!

####View queue status 

    qstat -Q


####View all jobs and all info (including array jobs)

    # if run as root ( on server node ), all jobs will be displayed
    # if run as a user ( on any node ), all jobs for the user will be displayed
    qstat -at


####Get config info about queues and torque server

    qmgr -c "print server"
    qmgr -c "print queue cpu_queue"


####Drain queues ( on server node )
    
    # if run as root, all jobs will be deleted 
    # if run as a user, all jobs for the user will be deleted
    qdel all
    

####Dump / Import configurations
    
    qmgr -c "print server" > torque.config
    cat torque.config | qmgr

##FAQ
**Q:** Jobs are running but not exiting correctly.

**A:** Ensure that jobs are being submitted from a directory that the executing user has write access to.


##DOCS:
http://www.adaptivecomputing.com/support/documentation-index/torque-resource-manager-documentation/