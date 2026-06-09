[Apify Clutch Cheerio](https://apify.com/memo23/apify-clutch-cheerio?fpr=data)

# Clutch.co Data Master Scraper

## Overview

Unleash the full potential of Clutch.co data with our Clutch.co Comprehensive Scraper. Gather extensive company details such as client reviews, project portfolios, verification statuses, and geographical locations effortlessly. This tool is designed to automate the data extraction process, ensuring you receive accurate and up-to-date information for market research, competitor analysis, and lead generation. Save time and resources by leveraging our advanced scraper to explore Clutch.co's vast database of business profiles.

## Features

Multiple Search Queries or categories: Supports scraping based on multiple search URLs, formatted as:

- [https://clutch.co/agencies/digital-marketing](https://clutch.co/agencies/digital-marketing)
- [https://clutch.co/agencies/creative](https://clutch.co/agencies/creative)
- [https://clutch.co/it-services](https://clutch.co/it-services)

Clutch.co Scraper supports the following features:

- **Scrape category lists like:** Development, Design, Marketing, etc.
- **Scrape company details:** Reviews, Ratings, Location, Website, etc.

## How to Use

1. **Set Up**: Create an account on Apify if you haven't already, and navigate to the Clutch.co Scraper actor.
2. **Input Configuration**: Enter your target Clutch.co category list URLs. These can be any category link here are some examples:

- [https://clutch.co/agencies/digital-marketing](https://clutch.co/agencies/digital-marketing)
- [https://clutch.co/agencies/creative](https://clutch.co/agencies/creative)
- [https://clutch.co/it-services](https://clutch.co/it-services)
3. **Customize Settings**: Adjust the scraper settings to your preference, including the max number of listings to scrape, maximum concurrency, minimum concurrency, max request retries and any specific data fields you wish to collect.
4. **Bypass Site Protection**: To successfully bypass the site's protection, it is highly recommended to use residential proxies from the country where you are scraping from. Using residential proxies is crucial as they help mimic the behavior of regular users from that specific region, significantly reducing the risk of detection and blocking. Without residential proxies, you may encounter difficulties with rate limiting, CAPTCHAs, or IP bans.
5. **Run the Scraper**: Launch the scraper on the Apify platform. You can monitor its progress and adjust settings as needed.
6. **Data Collection**: Extracted data will be available in your preferred format, with support for JSON, HTML, CSV, Excel, and other formats provided by Apify.

# Input Data

To initiate a search, you can provide input data in JSON format. Below is an example configuration for scraping agents with proxies and max items set to 100 and etc:

```
{
    "startUrls": [
        {
            "url": "https://clutch.co/us/agencies/creative"
        }
    ],
    "maxConcurrency": 10,
    "minConcurrency": 1,
    "maxRequestRetries": 10,
    "maxItems": 100,
    "proxyConfiguration": {
        "useApifyProxy": true
    }
}
```

## Output Structure

The scraper outputs data in the following structure:

```
{
    "name": "Density Labs",
    "url": "https://clutch.co/profile/density-labs",
    "tagline": "Your dev team bigger and better",
    "rating": "4.7",
    "reviewCount": "3 reviews",
    "verified": true,
    "minProjectSize": "$5,000+",
    "hourlyRate": "$25 - $49 / hr",
    "employeeSize": "10 - 49",
    "location": "Zapopan, Mexico",
    "serviceFocus": [
        {
            "service": "IT Staff Augmentation",
            "percentage": "70%"
        },
        {
            "service": "IT Strategy Consulting",
            "percentage": "20%"
        },
        {
            "service": "Custom Software Development",
            "percentage": "10%"
        }
    ],
    "clientQuote": "\"Their willingness to work with us and our needs is impressive.\"",
    "clientName": "Executive, Remine",
    "websiteUrl": "https://densitylabs.io/?utm_source=clutch.co&utm_medium=referral",
    "bio": "We're your strategic partner committed to delivering exemplary tech talent and elevating your standing within your organization.\nEffortless Team Scaling: Scaling your team shouldn't be a struggle. Density Labs offers a diverse pool of pre-vetted, highly skilled professionals, ready to contribute to your projects. Whether you're looking to expand rapidly or fill specific roles, our flexible approach ensures your team scales effortlessly.\nStreamlining Your Recruitment Process: At Density Labs, we understand the importance of time in the fast-paced world of recruitment. Our proven strategies and extensive network allow us to identify and present top-tier talent swiftly. Say goodbye to prolonged hiring processes, as we specialize in precision, presenting you only with candidates who perfectly match your requirements.\nExperience our services with complete peace of mind: Take advantage of our low-risk offer by signing up for our 3-month trial today. As a new client, you can benefit from our fully refundable trial, giving you the chance to explore our services and see for yourself the value we can bring to your business. \nWhat our partners are saying:\n“Density Labs’ high-quality engineers make them stand out from other providers.”\nSteven Fogel. VP of Web Applications, Ooma.\nDon't let recruitment challenges hinder your company's growth. Density Labs is here to transform your talent acquisition and management, providing you the competitive edge you need. Visit us at densitylabs.io to explore how we can tailor our solutions to precisely meet your needs.\nLet our experienced team do the work for you.\n<If you can dream it, we can code it>\nDensity Labs\nRead more...",
    "socialMediaLinks": [
        {
            "type": "linkedin",
            "url": "https://www.linkedin.com/company/densitylabs/"
        },
        {
            "type": "facebook",
            "url": "https://www.facebook.com/densitylabs"
        },
        {
            "type": "twitter",
            "url": "https://twitter.com/densitylabs"
        },
        {
            "type": "instagram",
            "url": "https://www.instagram.com/densitylabs/"
        }
    ],
    "locations": [
        {
            "name": "Headquarters",
            "streetAddress": "#6050 Plaza Acueducto",
            "locality": "Zapopan",
            "region": "",
            "country": "Mexico",
            "postalCode": "45118",
            "telephone": "3333171284",
            "employees": "41 - 49"
        },
        {
            "name": "Plano, TX,",
            "streetAddress": "5700 Granite Parkway",
            "locality": "Plano",
            "region": "TX",
            "country": "United States",
            "postalCode": "75024",
            "telephone": "",
            "employees": "2 - 9"
        }
    ],
    "profileDetails": {
        "verification": "Bronze Verified",
        "employees": "10 - 49",
        "founded": "Founded 2016",
        "languages": "2 languages",
        "timezone": "1 timezone",
        "min. project size": "$5,000+",
        "avg. hourly rate": "$25 - $49 / hr"
    },
    "totalReviews": "3",
    "chartPie": {
        "service_provided": {
            "legend_title": "Service Lines",
            "slices": [
                {
                    "percent": 0.7,
                    "name": "IT Staff Augmentation",
                    "url": "https://clutch.co/it-services/staff-augmentation"
                },
                {
                    "percent": 0.2,
                    "name": "IT Strategy Consulting",
                    "url": "https://clutch.co/it-services"
                },
                {
                    "percent": 0.1,
                    "name": "Custom Software Development",
                    "url": "https://clutch.co/developers"
                }
            ]
        },
        "focus": {
            "legend_title": "Focus",
            "charts": {
                "group_app_platform": {
                    "legend_title": "Application Platforms",
                    "slices": [
                        {
                            "percent": 0.45,
                            "name": "Heroku"
                        },
                        {
                            "percent": 0.45,
                            "name": "Linux server"
                        },
                        {
                            "percent": 0.1,
                            "name": "Amazon Application Development Framework"
                        }
                    ]
                },
                "group_low_code": {
                    "legend_title": "Low Code Development",
                    "slices": [
                        {
                            "percent": 1,
                            "name": "OutSystems"
                        }
                    ]
                },
                "group_no_code": {
                    "legend_title": "No Code Development",
                    "slices": [
                        {
                            "percent": 1,
                            "name": "Webflow"
                        }
                    ]
                },
                "group_pp_fw_group": {
                    "legend_title": "Frameworks and CMS",
                    "slices": [
                        {
                            "percent": 0.3,
                            "name": "Ruby on Rails"
                        },
                        {
                            "percent": 0.25,
                            "name": "React"
                        },
                        {
                            "percent": 0.2,
                            "name": "NodeJS"
                        },
                        {
                            "percent": 0.2,
                            "name": "React Native"
                        },
                        {
                            "percent": 0.05,
                            "name": "GatsbyJS"
                        }
                    ]
                },
                "group_pp_psl_group": {
                    "legend_title": "Programming & Scripting",
                    "slices": [
                        {
                            "percent": 0.3,
                            "name": "JavaScript"
                        },
                        {
                            "percent": 0.25,
                            "name": "Typescript"
                        },
                        {
                            "percent": 0.2,
                            "name": "Redux"
                        },
                        {
                            "percent": 0.2,
                            "name": "Ruby"
                        },
                        {
                            "percent": 0.05,
                            "name": "HTML5"
                        }
                    ]
                }
            }
        },
        "industries": {
            "legend_title": "Industries",
            "slices": [
                {
                    "percent": 0.2,
                    "name": "Business services"
                },
                {
                    "percent": 0.2,
                    "name": "Other industries"
                },
                {
                    "percent": 0.2,
                    "name": "Real estate"
                },
                {
                    "percent": 0.2,
                    "name": "Telecommunications"
                },
                {
                    "percent": 0.2,
                    "name": "eCommerce"
                }
            ]
        },
        "clients": {
            "legend_title": "Clients",
            "slices": [
                {
                    "percent": 0.7,
                    "name": "Small Business (<$10M)"
                },
                {
                    "percent": 0.3,
                    "name": "Midmarket ($10M - $1B)"
                }
            ]
        }
    },
    "serviceLines": [
        {
            "Name": "IT Staff Augmentation",
            "Slug": "field_pp_sl_staff_augmentation",
            "Group": "group_pp_group_acsi",
            "GroupName": "IT Consulting, SI & Managed Services",
            "MainPageUrl": "it-services/staff-augmentation",
            "MainPageCanonicalId": 1045000000000,
            "Percent": 70
        },
        {
            "Name": "IT Strategy Consulting",
            "Slug": "field_pp_sl_it_strategy2",
            "Group": "group_pp_group_acsi",
            "GroupName": "IT Consulting, SI & Managed Services",
            "MainPageUrl": "it-services",
            "MainPageCanonicalId": 1058000000000,
            "Percent": 20
        },
        {
            "Name": "Custom Software Development",
            "Slug": "field_pp_sl_application_dev",
            "Group": "group_pp_group_appdev",
            "GroupName": "Application development",
            "MainPageUrl": "developers",
            "MainPageCanonicalId": 1009000000000,
            "Percent": 10
        }
    ],
    "businessEntity": {
        "name": "Density Labs LLC",
        "source": "Texas Comptroller of Public Accounts",
        "jurisdictionOfFormation": "Texas",
        "dateOfFormation": "February 15, 2016",
        "status": "Active",
        "lastUpdated": "June 30, 2023",
        "ID": "0802391227"
    },
    "paymentLegalFilings": {
        "bankruptcy": "No",
        "taxLienFilings": "0",
        "judgementFilings": "0",
        "collectionsCount": "0",
        "source": "Creditsafe",
        "lastUpdated": "June 30, 2023"
    },
    "reviews": [
    {
        "name": "Engineering Resources for Real Estate SaaS Company",
        "datePublished": "July 12, 2023",
        "project": {
            "name": "Engineering Resources for Real Estate SaaS Company",
            "category": "Custom Software Development",
            "size": "Confidential",
            "length": "Jan. 2020 - Ongoing",
            "description": "Density Labs provides engineering resources for a real estate SaaS firm. These resources include managers and junior developers tasked with delivering new features and implementations to the client's product."
        },
        "review": {
            "rating": 5,
            "quality": 5,
            "schedule": 5,
            "cost": 5,
            "willingToRefer": 5,
            "comments": "Thanks to Density Labs' services, the client has achieved customer retention. The team has delivered tasks on time and is great at communicating any delays or missed requirements. They're truly receptive to feedback. Moreover, the resources are flexible and always willing to support the client."
        },
        "reviewer": {
            "title": "Executive, Remine",
            "name": "Anonymous",
            "industry": "Real estate",
            "size": "51-200 Employees",
            "location": "",
            "reviewType": "Online Review",
            "verified": "Verified"
        }
    },
    {
        "name": "Dev & QA Staff Augmentation for Telecommunications Company",
        "datePublished": "July 14, 2023",
        "project": {
            "name": "Dev & QA Staff Augmentation for Telecommunications Company",
            "category": "IT Staff Augmentation",
            "size": "Confidential",
            "length": "Jan. 2016 - Ongoing",
            "description": "Density Labs provides staff augmentation services for a telecommunications company. Density Labs provides Ruby on Rails developers, React frontend developers, and QA engineers for the client's internal team."
        },
        "review": {
            "rating": 4,
            "quality": 4.5,
            "schedule": 5,
            "cost": 3,
            "willingToRefer": 4,
            "comments": "Density Labs provides excellent resources who are easy to work with and have delivered a significant amount of work for the client. Density Labs’ teammates are good at meeting their individual requirements and use Jira, Slack, email, and stand-up meetings for project management and communication."
        },
        "reviewer": {
            "title": "VP of Web Applications, ooma",
            "name": "Steven Fogel",
            "industry": "Telecommunications",
            "size": "201-500 Employees",
            "location": "San Francisco, California",
            "reviewType": "Phone Interview",
            "verified": "Verified"
        }
    },
    {
        "name": "UI/UX Design Services for VoIP Communication Solutions Co",
        "datePublished": "July 10, 2023",
        "project": {
            "name": "UI/UX Design Services for VoIP Communication Solutions Co",
            "category": "Product DesignUX/UI Design",
            "size": "Confidential",
            "length": "Jan. 2022 - Ongoing",
            "description": "A VoIP solutions company has hired Density Labs to enhance their design team's capacity. Density Labs provides resources who have designed key elements of a new app, done concept work, and created prototypes."
        },
        "review": {
            "rating": 5,
            "quality": 5,
            "schedule": 4.5,
            "cost": 5,
            "willingToRefer": 5,
            "comments": "The client is happy with Density Labs' work and their time to completion. The team integrates well with the client's in-house team, using Jira for project management and delivering on or ahead of time. Their high-quality resources are valuable contributors to the client's projects and culture."
        },
        "reviewer": {
            "title": "Manager of  Product & UX Design, Ooma",
            "name": "Kevin Dyck",
            "industry": "Telecommunications",
            "size": "501-1,000 Employees",
            "location": "Sunnyvale, California",
            "reviewType": "Online Review",
            "verified": "Verified"
        }
    }
    ]
}
```

## Best Practices

- **Adhere to Clutch.co's Terms**: While the scraper is designed to bypass protections, it's essential to use it responsibly and not infringe on Indeed's terms of service.
- **Rate Limiting**: To minimize the risk of being blocked, configure request delays and limit the number of pages to scrape.

Support and help:

```
Me: https://peakdev.com
Report an issue
Share your experience
Request customization: webtester83@gmail.com
If you need anything else scraped, or this actor customized email me: webtester83@gmail.com
If you'd like an API of this service (no apify fee, just usage fee for the API), contact me: webtester83@gmail.com
```