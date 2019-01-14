## [WIKI Home](Home) -> Explorer API docs

At this point in time, explorer API does not do a lot of things. 

### Query balance of arbitrary wallet

``` java
BigDecimal balance = NKNExplorer.queryBalance("NTyV6Yq1NbYf2ggwMRvHNkLHnrVFaeeQVD");
```

Or with explicit asset to check (default is `tNKN`)

``` java
BigDecimal balance = NKNExplorer.queryBalance(Asset.T_NKN, "NTyV6Yq1NbYf2ggwMRvHNkLHnrVFaeeQVD");
```

### Check validity of NKN address

Checks whether given address is in correct NKN format and does not contain typos (unless the typos happen to be very very unlucky to pass address checksum)

```
String address = "NTyV6Yq1NbYf2ggwMRvHNkLHnrVFaeeQVD"; // Change/add/remove any char and see if it is still valid
System.out.println("Address " + address + " is " + (NKNExplorer.isAddressValid(address) ? "" : "not ") + "valid");
```

