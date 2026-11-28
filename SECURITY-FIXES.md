# Security fixes

This file lists the security fixes this kernel carries, in commit
order. Assigned CVE identifiers are listed in the corresponding commits.
A fix without an assigned id says "none assigned".

| Commit | Component | CVE | Upstream or own | Description |
| --- | --- | --- | --- | --- |
| `528bf27375e2` | sched (cpu cgroup) | none assigned | own | sched: Check permissions for every task in cpu_cgroup_allow_attach |
| `53ba40d6013f` | binder | CVE-2019-2181 | upstream, Linux 0b0509508bef (Todd Kjos) | binder: check for overflow when alloc for security context |
| `85e6b416d6f5` | binder | none assigned | own | binder: Reject transaction sizes that do not fit in size_t |
| `15381ca57823` | af_unix | CVE-2021-0920 | upstream, Linux cbcf01128d0a (Miklos Szeredi) | af_unix: fix garbage collect vs MSG_PEEK |
| `a6bc276e3ef5` | ION | none assigned | own | ion: Hold the client lock until the shared buffer is referenced |
| `94f40bdfe3b3` | ipv6 | CVE-2016-10142 | upstream, Linux 9d289715eb5c (Hagen Paul Pfeifer) | ipv6: stop sending PTB packets for MTU < 1280 |
| `7db1118ecc86` | netfilter xt_TCPMSS | CVE-2017-18017 | upstream, Linux 2638fd0f92d4 (Eric Dumazet) | netfilter: xt_TCPMSS: add more sanity tests on tcph->doff |
| `f79d51948f40` | ipv4 | CVE-2017-5970 | upstream, Linux 34b2cef20f19 (Eric Dumazet) | ipv4: keep skb->dst around in presence of IP options |
| `6b6c86e87564` | netfilter conntrack | none assigned | upstream, Linux 3bb398d925ec (Pablo Neira Ayuso) | netfilter: nf_ct_helper: disable automatic helper assignment |
| `c43a497193f1` | netfilter (defconfig) | none assigned | own | chagalllte_defconfig: Disable unused conntrack helpers |
| `a1f178db06ac` | Mali r15p0 kbase_mem_alias | CVE-2022-20186 | port (Arm Midgard r32p0), adapted | gpu: mali: Reject alias strides that overflow the region size |
| `044b07444c97` | Mali r15p0 user buffer import | CVE-2021-28664 | port (Arm Midgard r32p0) | gpu: mali: Pin user buffers writable when CPU or GPU may write them |
| `678825f19b99` | Mali r15p0 kbase_mmap | none assigned | port (Arm Midgard r32p0) | gpu: mali: Clear VM_MAY flags for access not requested at mmap |
| `dbd8b8948ec1` | Mali r15p0 imported user buffers | CVE-2022-36449 (partial: Project Zero issue 2327) | own | gpu: mali: Do not map imported user buffer pages to the CPU |
| `1bea96e753df` | Mali r15p0 kbase_vmap_prot | CVE-2022-46395 | own | gpu: mali: Do not vmap imported user buffer pages into the kernel |
| `4c4b962d8fdd` | Mali r15p0 kernel mappings | none assigned | port (Arm Midgard r32p0 kernel_mappings), adapted | gpu: mali: Keep pages mapped into the kernel from being freed |
| `c5e950b2cc56` | Mali r15p0 tracking page | CVE-2023-4211 | own | gpu: mali: Hold a reference on the tracking page mm |
| `ce4334d1abad` | Mali r15p0 JIT | CVE-2022-38181 | port (Arm Midgard r32p0 design), adapted | gpu: mali: Prevent user space from freeing JIT regions |
| `963453da0a32` | Mali r15p0 timeline stream | CVE-2023-26083 | own | gpu: mali: Restrict timeline stream acquisition to CAP_SYS_ADMIN |
| `bc5d94f4dc76` | bcmdhd WPS IE parser | CVE-2016-0801 | upstream, AOSP picoimx-3.14 2200e9453bf7 (Patrick Tjin) | net: wireless: bcmdhd: Do not print out device name on invalid length |
| `45da633f2353` | bcmdhd WPS IE parser | none assigned | own | bcmdhd: Check WPS attribute lengths before reading them |
| `0718a6f98b42` | bcmdhd event printer | none assigned | own | bcmdhd: Stop building the firmware event printer |
| `7ef529a2e9fc` | bcmdhd event parser | none assigned | own | bcmdhd: Bound the event data length without overflow |
| `77e801390124` | bcmdhd cfg80211 event queue | none assigned | own | bcmdhd: Cap the event data copied into the cfg80211 event queue |
| `dc2843033436` | bcmdhd WLC_E_IF and credit map | none assigned | own | bcmdhd: Check the payload length of interface and credit map events |
| `9fce63e884ef` | bcmdhd management frame events | none assigned | own | bcmdhd: Check management frame event lengths before parsing |
| `7cf62e58ed88` | bcmdhd receive path | none assigned | own | bcmdhd: Drop received frames shorter than an Ethernet header |
| `67c9cdf4d4ed` | bcmdhd roam channel cache | none assigned | own | bcmdhd: Limit the SSID length stored in the roam channel cache |
| `b70ae4db258c` | bcmdhd escan | none assigned | own | bcmdhd: Validate escan BSS records against the event length |
| `bc6beef3da01` | bcmdhd BSS reporting | none assigned | own | bcmdhd: Discard malformed BSS records before using them |
| `7212f0468eb0` | bcmdhd BDC protocol | none assigned | own | bcmdhd: Reject BDC data offsets beyond the received frame |
| `45227ac9caaa` | bcmdhd wlfc | none assigned | own | bcmdhd: Validate flow control TLVs before acting on them |
| `4a76178dda61` | bcmdhd wlfc MAC table | none assigned | own | bcmdhd: Reject MAC descriptors with an out-of-range interface id |
| `81874534a4c6` | bcmdhd wlfc hanger | none assigned | own | bcmdhd: Ignore transmit status for slots outside the hanger |
| `12efcec10c77` | bcmdhd host reorder | none assigned | own | bcmdhd: Keep host reorder indexes within the allocated ring |
| `6bb686804495` | bcmdhd host reorder | none assigned | own | bcmdhd: Keep the reorder pending count in step with the ring |
| `fd4cf62639c8` | bcmdhd PNO batch | none assigned | own | bcmdhd: Bound PNO batch results by the response buffer |
| `35d664808129` | bcmdhd PNO batch | none assigned | own | bcmdhd: Print PNO batch SSIDs by their stored length |
| `03f3de317ac0` | bcmdhd SDIO receive | none assigned | own | bcmdhd: Drop firmware event frames received on the data channel |
| `a322af2af23e` | bcmdhd scan results | none assigned | own | bcmdhd: Bound scan result lists by the results buffer |
| `7593a45ea386` | bcmdhd disconnect statistics | none assigned | own | bcmdhd: Bound the BSS record and IE reads for disconnect statistics |
| `51f11629a217` | bcmdhd BSS info | none assigned | own | bcmdhd: Check the TIM element length before reading the DTIM period |
| `6d917e7ba959` | bcmdhd association IEs | none assigned | own | bcmdhd: Copy only the association IEs that were fetched |
| `61585019b59f` | bcmdhd cfg80211 extra buffer | none assigned | own | bcmdhd: Hold usr_sync while the shared extra buffer is in use |
| `75668cc626c0` | bcmdhd disconnect | none assigned | own | bcmdhd: Release the BSS references taken on disconnect |
| `752a09152aab` | bcmdhd BSS info | none assigned | own | bcmdhd: Hold the current BSS entry until its IEs are parsed |
| `8051de52de22` | bcmdhd DHCP and EAPOL dumps | none assigned | own | bcmdhd: Stop building the DHCP and EAPOL packet dumps |
| `fa5423fd8a5d` | bcmdhd PNO net found | none assigned | own | bcmdhd: Bound PFN net found results by the event length |
| `7d764634fe26` | modem_v2 SIPC5 | none assigned | own | modem_v2: Reject the SIPC5 configuration with no defined header size |
| `4b3e56def42c` | modem_v2 SIPC5 | none assigned | own | modem_v2: Do not read an SIPC5 header before its bytes have arrived |
| `0ada6dfd05df` | modem_v2 SIPC5 | none assigned | own | modem_v2: Check the SIPC5 header is complete before parsing it |
| `8a7cd72c6d55` | modem_v2 SIPC5 | none assigned | own | modem_v2: Read the SIPC5 control header length as 16 bits |
| `aa4dbd497184` | modem_v2 SIPC5/HSIC | none assigned | own | modem_v2: Do not free the rx skb twice when SIPC5 deframing fails |
| `74aec9641c2e` | modem_v2 SIPC5 | none assigned | own | modem_v2: Reset the SIPC5 deframer after a failed frame |
| `809d2b866ac4` | modem_v2 SIPC5 | none assigned | own | modem_v2: Reject SIPC5 frames shorter than their own header |
| `6f73e51441a9` | modem_v2 SIPC5 | none assigned | own | modem_v2: Drop desynchronized SIPC5 fragments instead of panicking |
| `3fbc08860960` | modem_v2 SIPC5 RFS | none assigned | own | modem_v2: Reject SIPC5 RFS frame lengths that would wrap |
| `c33fbe5f8812` | modem_v2 SIPC5 | none assigned | own | modem_v2: Keep SIPC5 fragments of an unknown channel together |
| `600670ff60a2` | modem_v2 SIPC5 loopback | none assigned | own | modem_v2: Check the length before reading the IPC loopback command |
| `e6418943df47` | modem_v2 SIPC5 | none assigned | own | modem_v2: Clear only the reader frame state when a device is closed |
| `865ff51bb036` | modem_v2 HSIC | none assigned | own | modem_v2: Reset the SIPC5 deframer when an HSIC pipe is probed |
| `2c2ac1f33952` | modem_v2 SIPC5 | none assigned | own | modem_v2: Resynchronize the SIPC5 reader at frame starts |
| `0436b5889341` | modem_v2 HSIC | none assigned | own | modem_v2: Resubmit the HSIC receive URB after a rejected frame |
| `6be148e1a553` | SELinux extended permissions | CVE-2024-57931 | upstream, Linux 900f83cf376b (Thiébaud Weksteen) | selinux: ignore unknown extended permissions |
| `ff6e7e109cbe` | USB FunctionFS AIO | none assigned | upstream, Linux f63ec55ff904 (Sriharsha Allenki) | BACKPORT: usb: gadget: f_fs: Fix use after free issue as part of queue failure |
| `a8089c8a1483` | USB FunctionFS AIO | CVE-2016-7912 | upstream, Linux 38740a5b87d5 (Lars-Peter Clausen) | BACKPORT: usb: gadget: f_fs: Fix use-after-free |
| `4948f069acb0` | USB FunctionFS AIO | CVE-2024-36894 (equivalent own fix) | own | usb: gadget: f_fs: Fix the AIO error paths and cancellation |
