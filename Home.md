Welcome to the EPassportNFCReader wiki!

## Parsing MRZ
[ultimateMRZ](https://www.doubango.org/SDKs/mrz/docs/MRZ_parser.html) has different parsing logic compated to [this](https://github.com/aleksas/EPassportNFCReader/blob/master/app/src/main/java/com/alimert/passportreader/mlkit/text/TextRecognitionProcessor.java#L44-L56). [Wiki page](https://en.wikipedia.org/wiki/Machine-readable_passport)

## Biometric passports
[wiki page](https://en.wikipedia.org/wiki/Biometric_passport)

## Implementation
Code [uses](https://github.com/aleksas/EPassportNFCReader/blob/master/app/src/main/java/com/alimert/passportreader/ui/MainActivity.java#L233-L410) [BAC](https://en.wikipedia.org/wiki/Basic_access_control) to access data on card ([wiki](https://en.wikipedia.org/wiki/Biometric_passport#Data_protection)). Based on [ICAO-TR-PKI](https://www.icao.int/Security/FAL/TRIP/Documents/TR%20-%20LDS2-PKI%20March%202018%20V1.0.pdf) and [ICAO-TR-LDS](https://www.icao.int/Security/FAL/TRIP/Documents/TR%20-%20Logical%20Data%20Structure%20LDS%20for%20Storage%20of%20Data%20V20.7.pdf). See [JMRTD](https://jmrtd.org/) [passport service implementation](https://github.com/E3V3A/JMRTD/blob/master/jmrtd/src/org/jmrtd/PassportService.java)