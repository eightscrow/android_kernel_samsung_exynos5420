# Security fixes

This file lists the security fixes this kernel carries, in commit
order. Assigned CVE identifiers are listed in the corresponding commits.
A fix without an assigned id says "none assigned".

| Commit | Component | CVE | Upstream or own | Description |
| --- | --- | --- | --- | --- |
| `38ef5c166dd8` | sched (cpu cgroup) | none assigned | own | sched: Check permissions for every task in cpu_cgroup_allow_attach |
| `cfdcdbb89272` | binder | CVE-2019-2181 | upstream, Linux 0b0509508bef (Todd Kjos) | binder: check for overflow when alloc for security context |
| `bdd292b632b1` | binder | none assigned | own | binder: Reject transaction sizes that do not fit in size_t |
| `42c06084e6e0` | af_unix | CVE-2021-0920 | upstream, Linux cbcf01128d0a (Miklos Szeredi) | af_unix: fix garbage collect vs MSG_PEEK |
| `8d46a4dcb3f0` | ION | none assigned | own | ion: Hold the client lock until the shared buffer is referenced |
| `54ce98512a4b` | ipv6 | CVE-2016-10142 | upstream, Linux 9d289715eb5c (Hagen Paul Pfeifer) | ipv6: stop sending PTB packets for MTU < 1280 |
| `69b9b8676446` | netfilter xt_TCPMSS | CVE-2017-18017 | upstream, Linux 2638fd0f92d4 (Eric Dumazet) | netfilter: xt_TCPMSS: add more sanity tests on tcph->doff |
| `0d51037d6193` | ipv4 | CVE-2017-5970 | upstream, Linux 34b2cef20f19 (Eric Dumazet) | ipv4: keep skb->dst around in presence of IP options |
| `c505f55bc36e` | netfilter conntrack | none assigned | upstream, Linux 3bb398d925ec (Pablo Neira Ayuso) | netfilter: nf_ct_helper: disable automatic helper assignment |
| `759e9c5c9a8a` | netfilter (defconfig) | none assigned | own | chagalllte_defconfig: Disable unused conntrack helpers |
| `a5525271dab5` | Mali r15p0 kbase_mem_alias | CVE-2022-20186 | port (Arm Midgard r32p0), adapted | gpu: mali: Reject alias strides that overflow the region size |
| `f216aefababe` | Mali r15p0 user buffer import | CVE-2021-28664 | port (Arm Midgard r32p0) | gpu: mali: Pin user buffers writable when CPU or GPU may write them |
| `50c42253563b` | Mali r15p0 kbase_mmap | none assigned | port (Arm Midgard r32p0) | gpu: mali: Clear VM_MAY flags for access not requested at mmap |
| `90f7deff7d9f` | Mali r15p0 imported user buffers | CVE-2022-36449 (partial: Project Zero issue 2327) | own | gpu: mali: Do not map imported user buffer pages to the CPU |
| `d8c5c0039ae7` | Mali r15p0 kbase_vmap_prot | CVE-2022-46395 | own | gpu: mali: Do not vmap imported user buffer pages into the kernel |
| `c9be401bff50` | Mali r15p0 kernel mappings | none assigned | port (Arm Midgard r32p0 kernel_mappings), adapted | gpu: mali: Keep pages mapped into the kernel from being freed |
| `282da206916e` | Mali r15p0 tracking page | CVE-2023-4211 | own | gpu: mali: Hold a reference on the tracking page mm |
| `de4639edc176` | Mali r15p0 JIT | CVE-2022-38181 | port (Arm Midgard r32p0 design), adapted | gpu: mali: Prevent user space from freeing JIT regions |
| `4f668650de9e` | Mali r15p0 timeline stream | CVE-2023-26083 | own | gpu: mali: Restrict timeline stream acquisition to CAP_SYS_ADMIN |
| `dce2e4f2bcdc` | bcmdhd WPS IE parser | CVE-2016-0801 | upstream, AOSP picoimx-3.14 2200e9453bf7 (Patrick Tjin) | net: wireless: bcmdhd: Do not print out device name on invalid length |
| `954a01257c62` | bcmdhd WPS IE parser | none assigned | own | bcmdhd: Check WPS attribute lengths before reading them |
| `f4e05bc2b1be` | bcmdhd event printer | none assigned | own | bcmdhd: Stop building the firmware event printer |
| `2ee47104eb6b` | bcmdhd event parser | none assigned | own | bcmdhd: Bound the event data length without overflow |
| `8027db52707a` | bcmdhd cfg80211 event queue | none assigned | own | bcmdhd: Cap the event data copied into the cfg80211 event queue |
| `f2553a4b9c1f` | bcmdhd WLC_E_IF and credit map | none assigned | own | bcmdhd: Check the payload length of interface and credit map events |
| `214969ca0242` | bcmdhd management frame events | none assigned | own | bcmdhd: Check management frame event lengths before parsing |
| `2ea0d1ee9fc4` | bcmdhd receive path | none assigned | own | bcmdhd: Drop received frames shorter than an Ethernet header |
| `6103d430554d` | bcmdhd roam channel cache | none assigned | own | bcmdhd: Limit the SSID length stored in the roam channel cache |
| `056fea3fc6d7` | bcmdhd escan | none assigned | own | bcmdhd: Validate escan BSS records against the event length |
| `8e3a93a68d8b` | bcmdhd BSS reporting | none assigned | own | bcmdhd: Discard malformed BSS records before using them |
| `8245ee7bc4cf` | bcmdhd BDC protocol | none assigned | own | bcmdhd: Reject BDC data offsets beyond the received frame |
| `a72dbaebb711` | bcmdhd wlfc | none assigned | own | bcmdhd: Validate flow control TLVs before acting on them |
| `7e079885e5dd` | bcmdhd wlfc MAC table | none assigned | own | bcmdhd: Reject MAC descriptors with an out-of-range interface id |
| `655b58b70902` | bcmdhd wlfc hanger | none assigned | own | bcmdhd: Ignore transmit status for slots outside the hanger |
| `871bb477217a` | bcmdhd host reorder | none assigned | own | bcmdhd: Keep host reorder indexes within the allocated ring |
| `1a7e288e8bed` | bcmdhd host reorder | none assigned | own | bcmdhd: Keep the reorder pending count in step with the ring |
| `b8dcbbdc0dad` | bcmdhd PNO batch | none assigned | own | bcmdhd: Bound PNO batch results by the response buffer |
| `d6efa5c1dfb8` | bcmdhd PNO batch | none assigned | own | bcmdhd: Print PNO batch SSIDs by their stored length |
| `13cc9fa89378` | bcmdhd SDIO receive | none assigned | own | bcmdhd: Drop firmware event frames received on the data channel |
| `5ebf1b38e762` | bcmdhd scan results | none assigned | own | bcmdhd: Bound scan result lists by the results buffer |
| `c8e0ede0d86d` | bcmdhd disconnect statistics | none assigned | own | bcmdhd: Bound the BSS record and IE reads for disconnect statistics |
| `6133ade296ea` | bcmdhd BSS info | none assigned | own | bcmdhd: Check the TIM element length before reading the DTIM period |
| `fa9998410a48` | bcmdhd association IEs | none assigned | own | bcmdhd: Copy only the association IEs that were fetched |
| `10de9f0784dd` | bcmdhd cfg80211 extra buffer | none assigned | own | bcmdhd: Hold usr_sync while the shared extra buffer is in use |
| `3e0aa8de81cb` | bcmdhd disconnect | none assigned | own | bcmdhd: Release the BSS references taken on disconnect |
| `4da5df2c046b` | bcmdhd BSS info | none assigned | own | bcmdhd: Hold the current BSS entry until its IEs are parsed |
| `d4551351a65c` | bcmdhd DHCP and EAPOL dumps | none assigned | own | bcmdhd: Stop building the DHCP and EAPOL packet dumps |
| `0e1f767766a1` | bcmdhd PNO net found | none assigned | own | bcmdhd: Bound PFN net found results by the event length |
| `be8c346cb661` | modem_v2 SIPC5 | none assigned | own | modem_v2: Reject the SIPC5 configuration with no defined header size |
| `5afa5c0dc492` | modem_v2 SIPC5 | none assigned | own | modem_v2: Do not read an SIPC5 header before its bytes have arrived |
| `f4f4b72f9d09` | modem_v2 SIPC5 | none assigned | own | modem_v2: Check the SIPC5 header is complete before parsing it |
| `aa34ab2d38ff` | modem_v2 SIPC5 | none assigned | own | modem_v2: Read the SIPC5 control header length as 16 bits |
| `aa4ddc9a3365` | modem_v2 SIPC5/HSIC | none assigned | own | modem_v2: Do not free the rx skb twice when SIPC5 deframing fails |
| `29014d6ff2f1` | modem_v2 SIPC5 | none assigned | own | modem_v2: Reset the SIPC5 deframer after a failed frame |
| `e84f2883082a` | modem_v2 SIPC5 | none assigned | own | modem_v2: Reject SIPC5 frames shorter than their own header |
| `1e12f0a1c748` | modem_v2 SIPC5 | none assigned | own | modem_v2: Drop desynchronized SIPC5 fragments instead of panicking |
| `6e6e87e1cef0` | modem_v2 SIPC5 RFS | none assigned | own | modem_v2: Reject SIPC5 RFS frame lengths that would wrap |
| `d8f02ab7c99f` | modem_v2 SIPC5 | none assigned | own | modem_v2: Keep SIPC5 fragments of an unknown channel together |
| `4fc4628073ea` | modem_v2 SIPC5 loopback | none assigned | own | modem_v2: Check the length before reading the IPC loopback command |
| `6788a79c1720` | modem_v2 SIPC5 | none assigned | own | modem_v2: Clear only the reader frame state when a device is closed |
| `1d1dbc554a93` | modem_v2 HSIC | none assigned | own | modem_v2: Reset the SIPC5 deframer when an HSIC pipe is probed |
| `611ab8fe774e` | modem_v2 SIPC5 | none assigned | own | modem_v2: Resynchronize the SIPC5 reader at frame starts |
| `fb45f6b95874` | modem_v2 HSIC | none assigned | own | modem_v2: Resubmit the HSIC receive URB after a rejected frame |
| `5a54e738c91a` | SELinux extended permissions | CVE-2024-57931 | upstream, Linux 900f83cf376b (Thiébaud Weksteen) | selinux: ignore unknown extended permissions |
| `f1f81e39bdd5` | USB FunctionFS AIO | none assigned | upstream, Linux f63ec55ff904 (Sriharsha Allenki) | BACKPORT: usb: gadget: f_fs: Fix use after free issue as part of queue failure |
| `740615a5ea63` | USB FunctionFS AIO | CVE-2016-7912 | upstream, Linux 38740a5b87d5 (Lars-Peter Clausen) | BACKPORT: usb: gadget: f_fs: Fix use-after-free |
| `d58abf0f669c` | USB FunctionFS AIO | CVE-2024-36894 (equivalent own fix) | own | usb: gadget: f_fs: Fix the AIO error paths and cancellation |
