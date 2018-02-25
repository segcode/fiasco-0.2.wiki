# Transport Protocol

**Note**: This page applies to the data link layer/layer2 protocol. It is independent from the implementation of the actual RF modulation, for the latter see the transmitter wiki page.

As we're attempting to transmit live camera data, a more efficient transport protocol than last year's text-based version is needed.

A simple binary protocol for the data link layer could use simple bit stuffing and preambles to implement framing and to support multiple frametypes, e.g. GPS data, raw camera data, IMU data.

The current test implementation uses the code 1111 1110 as preamble and bit stuffing to avoid this sequence from ever occurring in the payload data. The first byte following the preamble is used to determine the frametype (0 to 255, thus allowing 255 different frametypes for telemetry data). All remaining bits are interpreted as payload. This allows for frames of any length, from just one byte to several hundred bytes, e.g. an image line.

_efficiency_: The use of binary data makes this approach way more efficient than text-based protocols. The overhead depends on the transmitted data (due to bit stuffing), the worst-case overhead is 12.5% + 2 byte per frame. On normally distributed data the overhead drops to <1% + 2 bytes per frame. Best-case overhead is 2 bytes per frame.
_Comparison to simple text-based protocols_: Text would use at least 1Byte identifier, e.g. "I" for IMU data. Same overhead as proposed protocol (+preamble). The 6 (Acceleration+Gyro) 32bit values encoded in plain ASCII (base 10 number system) would require ~1Byte per 3.x bit. Required payload: Around 60 byte, depending on precision of transmitted floating point number. Proposed protocol: 24 byte payload. Result: More than two times more efficient.


Example

| Preamble                | Frametype   |  payload | 
| :--------------- |:-------------| :---------- |
| 11111110      | 0000 0011    | 1001 1110 0111 1110 1000 1100 1111 0011 1111 0100 0100 ... |
| _fixed preamble_      | frametype 3, e.g. GPS position data | actual payload |
| 11111110      | 0000 0001    | 1001 1110 |
| _fixed preamble_      | frametype 1 | very short payload, that'd be an inefficient transmission |
| 11111110      | 0000 1000    | 1001 1110 0111 1110 1000 1100 1111 0011 1111 0100 0110 0111 1001 1111 1010 0011 0011 1100 1111 1101 ... |
| _fixed preamble_      | frametype 8, e.g. camera line | long payload, high entropy, thus efficient encoding, overhead prob. < 2% |