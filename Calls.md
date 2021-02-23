# Calls

## Apple IAP Resume

```text
GET /WebObjects/MZFastFinance.woa/wa/inAppCheckDownloadQueue
```

## Apple IAP SKUs

Apple makes a call for the product SKUs of the form

```text
GET /WebObjects/MZStore.woa/wa/fetchSoftwareAddOns?icuLocale=en_US&bvrs=1&bid=com.example&offerNames=productX,productY HTTP/1.1
```