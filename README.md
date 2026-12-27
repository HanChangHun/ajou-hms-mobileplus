# MobilePlus prototype

This [MobilePlus](https://dl.acm.org/doi/10.1145/3081333.3081348) prototype compares local Android calculations with calls to an AIDL service. It was developed at Ajou University's HMS Lab in winter 2021.

Open one project at a time in Android Studio.

- [CalcLocal](CalcLocal/) runs the calculator in the `app` module.
- [CalcRPC](CalcRPC/) and [CalcRPC-R](CalcRPC-R/) use separate apps. Install `aidlserver` before running `aidlclient`.

The [AOSP scripts](aosp/) use fixed paths. Check them against your Android source tree before running them.
