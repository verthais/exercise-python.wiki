Below are some references:

CKA certification (non-expired) is required to sit for this exam.

Certified Kubernetes Security Specialist (CKS): https://www.cncf.io/certification/cks/

Exam Curriculum (Topics): https://github.com/cncf/curriculum

Candidate Handbook: https://www.cncf.io/certification/candidate-handbook

Exam Tips: https://docs.linuxfoundation.org/tc-docs/certification/important-instructions-cks

Frequently asked questions for CKS exam: https://docs.linuxfoundation.org/tc-docs/certification/faq-cka-ckad-cks

<!-- Use the code – DEVOPS15 – while registering for the CKS exam at Linux Foundation to get a 15% discount. -->

---

Reference links

Download the CIS benchmark PDF’s from the below link:

https://www.cisecurity.org/cis-benchmarks/#kubernetes

Go to the `Server Software` section and click on the `Virtualization`. 

There you will see multiple items that fall into the virtualization category such as VMware, docker and kubernetes. Now, move on to the Kubernetes and expand it to see more options then download CIS Kubernetes Benchmark version 1.6.0.

Download the CIS CAT tool’ from the below link: 

https://www.cisecurity.org/cybersecurity-tools/cis-cat-pro/cis-benchmarks-supported-by-cis-cat-pro/

Reference links

I have uploaded the Kubernetes Certificate Health Check Spreadsheet here:

https://github.com/mmumshad/kubernetes-the-hard-way/tree/master/tools

Feel free to send in a pull request if you improve it.

Below are some references:

https://redlock.io/blog/cryptojacking-tesla

https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/

https://github.com/kubernetes/dashboard

[https://www.youtube.com/watch?v=od8TnIvuADg ](https://www.youtube.com/watch?v=od8TnIvuADg)

https://blog.heptio.com/on-securing-the-kubernetes-dashboard-16b09b1b7aca

https://github.com/kubernetes/dashboard/blob/master/docs/user/access-control/creating-sample-user.md

Below are some references:

https://kubernetes.io/docs/setup/release/notes

# They moved release notes to their own Kubernetes GitHub repository.

https://github.com/kubernetes/kubernetes/tree/master/CHANGELOG


---

https://github.com/kubernetes/kubernetes/releases

https://github.com/kubernetes/design-proposals-archive/blob/main/release/versioning.md

https://github.com/kubernetes/design-proposals-archive/blob/main/api-machinery/api-group.md

https://blog.risingstack.com/the-history-of-kubernetes/

https://kubernetes.io/docs/setup/version-skew-policy

Access course notes and code in the below GitHub repository:

https://github.com/kodekloudhub/certified-kubernetes-security-specialist-cks-course

# Securing Control Plane Communications with Ciphers

As we have already covered in previous lectures, communication between clients and API server, and also between the Kubernetes components is by way of Mutual TLS (mTLS). TLS works by use of Public Key Encryption, and the encryption is performed by cryptographic mathematical algorithms known as ciphers. Mathematicians discover new ciphers from time to time that are more secure than their predecessors.

Each time a new cipher is discovered, it has to work its way into general usage, that is, that the software libraries that implement encryption need to be updated with the new cipher, whilst remaining compatible with the existing well-known ciphers. These updates have to find their way into all software that makes use of HTTPS (TLS) protocols including, but not limited to

    Browsers
    Web clients (e.g. curl, wget)
    Web servers (e.g. IIS, nginx, apache etc)
    Layer 7 appliances (e.g. AWS Application Load Balancer, Web Application Firewalls)
    Kubernetes components (API server, controller manager, kubelet, scheduler)
    etcd

When a TLS connection is established, the cipher to use is negotiated between the two ends, and usually the strongest possible cipher that both ends know is selected. The ciphers available to each end of the connection depend on how old that software is, and thus which ciphers are known to it.

Most TLS aware software packages, and for the purpose of CKS, this includes all the control plane components and etcd, have the ability to limit which ciphers should be available for negotiation when a connection is being established. Limiting the available ciphers to the newer (stronger) ones prevents older clients that do not have the newer ciphers from establishing a connection which may be able to be compromised due to use of an older (weaker) cipher for which a known exploit is available.
Ciphers and the Kubernetes Control Plane

All the control plane components (API server, controller manager, kubelet, scheduler) have the following two optional arguments:

    --tls-min-version – This argument sets the minimum version of TLS that may be used during connection negotiation. Possible values: VersionTLS10, VersionTLS11, VersionTLS12, VersionTLS13, for TLS 1.0 thru TLS 1.3 respectively. The default is VersionTLS10.
    --tls-cipher-suites – This argument sets a comma-separated list of cipher suites that may be used during connection negotiation. There are many of these, and the full list may be found on the [api server argument page](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-apiserver/). If this argument is omitted, the default value is the list provided by the [GoLang cipher suites package](https://go.dev/src/crypto/tls/cipher_suites.go#L53).

etcd also has a command line argument to set cipher suites. Thus it is possible to secure api server → etcd communication to use only specific ciphers that they have in common. You would most likely want to select the newest/strongest.

    --cipher-suites – This argument sets a comma-separated list of cipher suites that may be used during connection negotiation. If this argument is omitted, the default value is the list provided by the [GoLang cipher suites package](https://go.dev/src/crypto/tls/cipher_suites.go#L53).

Be aware that not all combinations of cipher suites and TLS versions are compatible with each other. If you set --tls-min-version to VersionTLS13, there will be certain ciphers that can’t be used so explicitly specifying an incompatible cipher with --tls-cipher-suites would cause API server to not come back up.

Should you encounter an exam question relating to ciphers, you will be told which one(s) to use by the question.
Example

Restrict communication between etcd and api server to the cipher TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256 and also restrict the api server minimum TLS version to TLS 1.2

    Edit the API server manifest and add the following two arguments

    --tls-min-version=VersionTLS12
    --tls-cipher-suites=TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256

    Edit the etcd manifest and add the following argument

    --cipher-suites=TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256

    Wait for both pods to restart. This may take a minute or more.

If for some reason one or both pods don’t come back up, you should diagnose the cause [like this](https://github.com/kodekloudhub/community-faq/blob/main/docs/diagnose-crashed-apiserver.md).

---

[Back to Course](https://kodekloud.com/courses/certified-kubernetes-security-specialist-cks/)
Certified Kubernetes Security Specialist (CKS)
0% Complete
0/158 Steps

    Introduction
    4 Topics
    Understanding the Kubernetes Attack Surface
    2 Topics
    Cluster Setup and Hardening
    58 Topics
    System Hardening
    30 Topics
        Section Introduction (01:30)
        Least Privilege Principle (05:16)
        Minimize host OS footprint Intro (00:51)
        Limit Node Access (05:48)
        Lab - Limit Node Access
        SSH Hardening (05:49)
        Reference links
        Privilege Escalation in Linux (03:05)
        Lab - SSH Hardening and sudo
        Remove Obsolete Packages and Services (02:56)
        Reference links
        Restrict Kernel Modules (02:31)
        Identify and Disable Open Ports (02:21)
        Reference links
        Lab - Identify open ports, remove packages services
        Minimize IAM roles (05:46)
        Minimize external access to the network (02:12)
        UFW Firewall Basics (05:55)
        Lab - UFW Firewall
        Linux Syscalls (04:20)
        AquaSec Tracee (03:20)
        Restrict syscalls using seccomp (08:37)
        Implement Seccomp in Kubernetes (07:51)
        Lab - Seccomp
        AppArmor (04:09)
        Creating AppArmor Profiles (05:11)
        AppArmor in Kubernetes (02:44)
        Linux Capabilities (04:05)
        Lab - AppArmor
        Feedback
    Minimize Microservice Vulnerabilities
    27 Topics
    Supply Chain Security
    11 Topics
    Monitoring, Logging and Runtime Security
    13 Topics
    Mock Exams
    5 Topics

System Hardening > Reference links
In Progress
[← Previous](https://kodekloud.com/topic/identify-and-disable-open-ports/)
[Next→](https://kodekloud.com/topic/lab-identify-open-ports-remove-packages-services/)
Reference links

Download the CIS benchmark PDF’s from the below link:

https://www.cisecurity.org/cis-benchmarks/

Go to the `Operating Systems` section and search for the `Distribution Independent Linux`. Expand it to see more options then download CIS Benchmark.

Below are some references:

https://access.redhat.com/security/cve/cve-2019-3874

https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#check-required-ports

Reference links

Download the CIS benchmark PDF’s from the below link:

https://www.cisecurity.org/cis-benchmarks/

Go to the `Operating Systems` section and search for the `Distribution Independent Linux`. Expand it to see more options then download CIS Benchmark.


Reference links

Download the CIS benchmark PDF’s from the below link:

https://www.cisecurity.org/cis-benchmarks/

Go to the `Operating Systems` section and search for the `Distribution Independent Linux`. Expand it to see more options then download CIS Benchmark.


Reference links

Below are some references:

https://falco.org/docs/getting-started/installation/

https://github.com/falcosecurity/charts/tree/master/falco

https://falco.org/docs/rules/supported-fields/

https://falco.org/docs/rules/default-macros/

https://falco.org/docs/configuration/

 
