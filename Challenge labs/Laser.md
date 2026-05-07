Writable share
    → LNK triggers auto-auth
        → relay captures admin creds for MS02
            → MS02 access reveals pcap
                → pcap leaks yulia's creds
                    → yulia has GenericWrite on DA
                        → targeted kerberoast gets DA hash
                            → crack hash → full domain control