# NSW RSL Sub-Branches and Clubs Directory

A comprehensive directory of RSL (Returned and Services League) Sub-Branches and Clubs in New South Wales, Australia.

## Overview

This repository contains a structured dataset of RSL Sub-Branches and RSL Clubs across NSW. The data is organized by region and includes contact information where available.

**Total RSL Sub-Branches in NSW:** 315+ (as reported by RSL NSW)

## Important Distinction: Sub-Branches vs Clubs

It's important to understand that **RSL Sub-Branches and RSL Clubs are separate entities**:

- **RSL Sub-Branches** are charitable organizations that support veterans and their families. They operate under the RSL NSW Constitution and are registered charities. Sub-Branches do not own or operate licensed clubs, nor do they sell alcohol or facilitate gambling.

- **RSL Clubs** are commercial hospitality venues (licensed clubs) that may use the RSL name but operate independently. Some RSL sub-branches lease property to RSL clubs, but they do not own the club entity.

While some sub-branches and clubs may be co-located, they remain separate organizations.

## Data Structure

The data is stored in JSON format at `data/nsw-rsl-clubs.json` and organized by geographic region:

### Regions Covered

| Region | Description |
|--------|-------------|
| Sydney Metropolitan | CBD, Eastern Suburbs, Inner West, Northern Beaches, North Shore, Parramatta/Hills, Western Sydney, South Western Sydney, St George/Sutherland |
| Blue Mountains | Katoomba and surrounds |
| Central Coast | Gosford to Wyong |
| Hunter | Newcastle and surrounds |
| Lake Macquarie | Swansea, Cardiff, and surrounds |
| Illawarra | Wollongong and surrounds |
| South Coast | Nowra to Bega |
| Southern Highlands | Moss Vale, Bowral |
| North Coast | Port Macquarie to Grafton |
| Northern Rivers | Ballina, Byron, Lismore, Tweed |
| New England | Tamworth, Armidale, Inverell |
| Central West | Dubbo, Bathurst, Orange |
| Riverina | Wagga Wagga, Albury, Griffith |
| Far West | Broken Hill area |

### Data Fields

Each entry may include:
- `name` - Name of the sub-branch or club
- `type` - Either "sub-branch", "club", or "district-council"
- `address` - Physical address
- `phone` - Contact phone number
- `email` - Contact email
- `website` - Official website URL
- `meeting_time` - For sub-branches, when meetings are held
- `meeting_location` - Where meetings take place
- `notes` - Additional information

## Official Sources

For the most up-to-date information, please refer to the official directories:

- **RSL NSW Sub-Branch Finder**: https://rslnsw.org.au/get-involved/find-a-sub-branch/
- **RSL & Services Club Association**: https://rslservicesclubs.com.au/membership/member-clubs-directory/
- **ClubsNSW**: https://www.clubsnsw.com.au/about-us/clubs

## RSL NSW Head Office

**Address:** ANZAC House, 245 Castlereagh Street, Sydney NSW 2000
**Phone:** (02) 9264 8188
**Email:** support@rslnsw.org.au
**Website:** https://rslnsw.org.au/

## Usage

```javascript
// Example: Load and parse the data
const fs = require('fs');
const data = JSON.parse(fs.readFileSync('data/nsw-rsl-clubs.json', 'utf8'));

// Access Sydney metropolitan clubs
const sydneyClubs = data.regions.sydney_metropolitan;

// Get all Northern Beaches RSL clubs
const northernBeaches = sydneyClubs.northern_beaches;
```

```python
# Example: Load and parse the data in Python
import json

with open('data/nsw-rsl-clubs.json', 'r') as f:
    data = json.load(f)

# Access all regions
for region_name, locations in data['regions'].items():
    print(f"Region: {region_name}")
```

## Contributing

If you notice any inaccuracies or have updates to the data:

1. Verify information against official RSL NSW sources
2. Submit a pull request with your corrections
3. Include source references for any changes

## Disclaimer

This data has been compiled from publicly available sources and may not be complete or fully up-to-date. For official information, always consult the RSL NSW website or contact the relevant sub-branch or club directly.

## License

This data is provided for informational purposes. RSL and related trademarks belong to their respective owners.

---

*Last updated: February 2026*
