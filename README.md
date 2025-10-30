# CTF Setup

## CTFd

### Create user

You can run this script to create user:

```python
#!/usr/bin/env python3

import argparse
import pandas as pd
from checklib import rnd_password
import requests as re
from concurrent.futures import ThreadPoolExecutor


def get_data(infile, region_col, mail_col):
    df = pd.read_excel(infile)
    data = []

    for i in range(df.shape[0]):
        name = '[MB] ' if df.iloc[i, region_col] == 'Miền Bắc' else '[MN] '
        name += f'{df.iloc[i, 1].title()} - {df.iloc[i, 2].upper().strip()}'
        mail = df.iloc[i, mail_col].strip()
        mail = (mail.split('@')[0].upper() + '@' + mail.split('@')[1]) if mail.endswith('actvn.edu.vn') else mail
        data.append({'name': name, 'email': mail})
    return data


def request_create_account(data, token, url):
    headers = {
        'Authorization': f'Token {token}',
        "Content-Type": "application/json"
    }
    res = re.post(url.rstrip('/') + '/api/v1/users', headers=headers, json=data)

    if res.json().get('success'):
        print(f"[+] Success - {data['name']} - {data['email']}")
        return 1, data
    else:
        print(f"[-] Fail - {data['name']} - {data['email']}")
        print(res.json().get('errors'))
        return 0, data


def create_accounts(datas, outfile, token, url, threads):
    creds = {
        'Name': [],
        'Email': [],
        'Password': []
    }
    formatted_data = []
    for data in datas:
        password = rnd_password(12)
        data = {
            "name": data['name'],
            "email": data['email'],
            "password": password,
            "type": "user",
            "verified": False,
            "hidden": False,
            "banned": False,
            "fields": []
        }
        formatted_data.append(data)

    with ThreadPoolExecutor(max_workers=threads) as executor:
        results = list(executor.map(lambda d: request_create_account(d, token, url), formatted_data))

    for status, data in results:
        if status == 1:
            creds['Name'].append(data['name'])
            creds['Email'].append(data['email'])
            creds['Password'].append(data['password'])
        else:
            print('[-] User creation failed, skipping...')

    df = pd.DataFrame(creds)
    df.to_excel(outfile, index=False)


def main():
    parser = argparse.ArgumentParser(description="Bulk add users to CTFd from Excel file")
    parser.add_argument("infile", help="Path to input Excel file")
    parser.add_argument("outfile", help="Path to output Excel file for credentials")
    parser.add_argument("--token", required=True, help="CTFd admin API token")
    parser.add_argument("--url", required=True, help="CTFd base URL, e.g. https://ctf.example.com/")
    parser.add_argument("--threads", type=int, default=10, help="Number of concurrent requests (default: 10)")
    parser.add_argument("--region-col", type=int, default=0, help="Column index for region (default: 0)")
    parser.add_argument("--mail-col", type=int, default=3, help="Column index for email (default: 3)")

    args = parser.parse_args()

    datas = get_data(args.infile, args.region_col, args.mail_col)
    create_accounts(datas, args.outfile, args.token, args.url, args.threads)


if __name__ == '__main__':
    main()
```

## Services

Setup portainer for convenience access to docker:

```bash
docker volume create portainer_data
docker run -d -p 8000:8000 -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce:latest
```

## First blood announcer

Clone this repo: https://github.com/jordanbertasso/ctfd-solve-announcer-discord

When the competition started, get 1 user token and run with command:

```bash
docker build . -t ctfd-solve-announcer-discord
docker run -d \
    -e WEBHOOK_URL=<YOUR_WEBHOOK_URL> \
    -e CTFD_URL=<YOUR_CTFD_APP_URL> \
    -e CTFD_API_KEY=<YOUR_CTFD_API_KEY> \
    -it ctfd-solve-announcer-discord
```