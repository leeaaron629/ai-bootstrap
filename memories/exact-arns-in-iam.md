---
name: exact-arns-in-iam
description: "Use exact resource ARNs in IAM grants, not suffix wildcards like -??????, unless the user asks"
metadata:
  type: feedback
---

Use the exact resource ARN in IAM grants. Don't use `-??????` or other wildcards unless the user asks for them.
