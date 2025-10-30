[📋 Table of Contents](../toc.md)

---

# Environment Considerations for RMS

## Network Considerations

Both DECnet and Uniface provide transparent network connectivity, although Uniface is more efficient. This is because DECnet uses two network channels for every open file, whereas a Uniface connection uses only two, regardless of the number of files which are open. 

If you use DECnet to access RMS files on another node, use assignments in an assignment file to tell Uniface where to look for the data. Remember, however, that DECnet handles RMS records with a maximum size of four kilobytes by default, whereas Uniface allows up to eight-kilobyte records. You can set the RMS_DFNBC parameter to 16 (kilobytes) with SYSGEN to change the DECnet default. Set the MAXBUF parameter to 8192. 

## I/O channels

Two I/O channels are open for each open file.