# Field logs

Traces uploaded from the i-DATUM handset land here, one file per push:
`YYYYMMDD-HHMMSS_<meter serial>.md`.

Each file carries the probe interface, baud rate, auto/manual sweep mode, association state
and HLS status, followed by the HDLC/DLMS APDU hex captured on the handset.

The app commits here with a fine-grained token limited to Contents: read and write. Rotate or
revoke that token when a handset leaves the field.
