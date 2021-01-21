## HTTP Error codes
403 - Request Header Fields Too Large

Solution: Set IIS Server configuration "Transfer-encoding" to 0 header limit. [Better to find the limit you need and set it to that.]