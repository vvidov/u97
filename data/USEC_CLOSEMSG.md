[📋 Table of Contents](../toc.md)

---

# USEC_CLOSEMSG

Builds the messages that are used in the disconnection protocol

## Use

SMTP security drivers

## Expected Input

Properties, Parameters

InBuf, InDataLen, InBufLen

DrvArea

## Expected Output

OutBuf, OutDataLen, OutBufLen

ErrMsg, ErrMsgLen

DrvArea

## Return Status

USEC_SUCCESS

USEC_ERROR

## Description

The USEC_CLOSEMSG function is called when the connection is to be closed. It builds the messages that are used in the disconnection protocol. The function is called repeatedly with the servers responses until it indicates that the protocol is complete or has failed. 

USEC_CLOSEMSG is the counterpart of USEC_OPENMSG, which provides more information about the way these functions should be used.