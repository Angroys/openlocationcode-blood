# openlocationcode-blood: a port of the Python library openlocationcode in Blood

openlocationcode-blood is an independent port of part of the Python library [openlocationcode](https://github.com/google/open-location-code) 1.0.1 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: Google's plus codes for places. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/geo.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

All functions: `encode`, `decode`, `isValid`, `isShort`, `isFull`, `shorten` and `recoverNearest`

**Limits:** A longitude beyond a million degrees is refused. The original loops for a very long time there.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/openlocationcode-blood.git
cd openlocationcode-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("openlocationcode")
```

## Tests

4 tests in Blood, and 5868 cases with the same result as the original. The port refused 6 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Encode 500 places | 2.19 | 0.794 | 2.8 times faster |
| Decode 500 codes | 5.59 | 1.42 | 3.9 times faster |
| Shorten 500 codes | 7.83 | 1.33 | 5.9 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can openlocationcode-blood replace the Python library openlocationcode?

Only for the part it covers: All functions: `encode`, `decode`, `isValid`, `isShort`, `isFull`, `shorten` and `recoverNearest`. A longitude beyond a million degrees is refused. The original loops for a very long time there. For input it does not cover it stops with an error. You build it yourself, and importing openlocationcode still loads the original.

### Is openlocationcode-blood faster than openlocationcode?

In the main task (Encode 500 places) this project measured 2.19 ms for the original and 0.794 ms for the Blood version, which is 2.8 times faster. No measured task was slower.

### Does openlocationcode-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under Apache-2.0, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
