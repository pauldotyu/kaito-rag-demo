# KAITO RAG Demo

Provision an AKS cluster with KAITO controllers and deploy a workspace and RAG engine to demonstrate retrieval augmented generation using a sample pet supply store application.

```sh
kubectl apply -f ragengine.yaml
```

Deploy the sample pet supply store application.

```sh
kubectl apply -f aks-store-quickstart.yaml
```

Port-forward the workspace and ask the assistant about the products in the store.

```sh
kubectl port-forward svc/wks-gpt-oss-20b 8000:80
```

Get the store front IP address and use it to fetch product data, transform it into the required format, and index it into the RAG engine.

```sh
STORE_IP=$(kubectl get service store-front -ojsonpath='{.status.loadBalancer.ingress[0].ip}')

curl http://$STORE_IP/api/products | jq
```

Prepare the product data to index in RAG engine.

```sh
curl http://$STORE_IP/api/products | jq --arg store_ip "$STORE_IP" '{
  index_name: "store_index",
  documents: [
    .[] | {
      text: "\(.name) - \(.description) Price: $\(.price)",
      metadata: {
        author: "Contoso Pet Supply",
        category: (
          if (.name | test("cat|Cat|feline|kitty"; "i")) then "Cat Toys"
          elif (.name | test("dog|Dog|Doggy"; "i")) then "Dog Toys"
          elif (.name | test("Bed|bed"; "i")) then "Pet Beds"
          elif (.name | test("Life Jacket|Jacket"; "i")) then "Pet Accessories"
          else "Pet Toys"
          end
        ),
        url: "http://\($store_ip)/product/\(.id)"
      }
    }
  ]
}' > store_products.json
```

Port-forward the RAG engine service to localhost.

```sh
kubectl port-forward service/rag-engine 5000:80 &
```

Index the product data into the RAG engine.

```sh
curl -X POST http://localhost:5000/index \
-H "Content-Type: application/json" \
-d @store_products.json | jq
```
