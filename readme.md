ubuntu@ip-172-31-44-60:~/k8s-advanced-devops-app/k8s$ kubectl get hpa -n devops
NAME          REFERENCE            TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
backend-hpa   Deployment/backend   43%/50%   2         5         5          35m
ubuntu@ip-172-31-44-60:~/k8s-advanced-devops-app/k8s$ kubectl get hpa -n devops -w
NAME          REFERENCE            TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
backend-hpa   Deployment/backend   43%/50%   2         5         5          35m
backend-hpa   Deployment/backend   42%/50%   2         5         5          35m
backend-hpa   Deployment/backend   41%/50%   2         5         5          36m
backend-hpa   Deployment/backend   43%/50%   2         5         5          36m
backend-hpa   Deployment/backend   45%/50%   2         5         5          36m
backend-hpa   Deployment/backend   42%/50%   2         5         5          36m
backend-hpa   Deployment/backend   43%/50%   2         5         5          37m
backend-hpa   Deployment/backend   47%/50%   2         5         5          37m
backend-hpa   Deployment/backend   42%/50%   2         5         5          37m
backend-hpa   Deployment/backend   44%/50%   2         5         5          38m
backend-hpa   Deployment/backend   46%/50%   2         5         5          38m
backend-hpa   Deployment/backend   47%/50%   2         5         5          38m
backend-hpa   Deployment/backend   44%/50%   2         5         5          38m
backend-hpa   Deployment/backend   43%/50%   2         5         5          39m
backend-hpa   Deployment/backend   45%/50%   2         5         5          39m
backend-hpa   Deployment/backend   46%/50%   2         5         5          39m
backend-hpa   Deployment/backend   43%/50%   2         5         5          40m
backend-hpa   Deployment/backend   46%/50%   2         5         5          40m
backend-hpa   Deployment/backend   43%/50%   2         5         5          41m
backend-hpa   Deployment/backend   42%/50%   2         5         5          41m
backend-hpa   Deployment/backend   47%/50%   2         5         5          41m
backend-hpa   Deployment/backend   45%/50%   2         5         5          42m
backend-hpa   Deployment/backend   44%/50%   2         5         5          42m
backend-hpa   Deployment/backend   45%/50%   2         5         5          43m
backend-hpa   Deployment/backend   43%/50%   2         5         5          43m
backend-hpa   Deployment/backend   47%/50%   2         5         5          44m
backend-hpa   Deployment/backend   43%/50%   2         5         5          44m
backend-hpa   Deployment/backend   42%/50%   2         5         5          44m
backend-hpa   Deployment/backend   46%/50%   2         5         5          45m
backend-hpa   Deployment/backend   43%/50%   2         5         5          45m
backend-hpa   Deployment/backend   41%/50%   2         5         5          45m
backend-hpa   Deployment/backend   42%/50%   2         5         5          45m
backend-hpa   Deployment/backend   43%/50%   2         5         5          46m
backend-hpa   Deployment/backend   46%/50%   2         5         5          46m
backend-hpa   Deployment/backend   42%/50%   2         5         5          46m
backend-hpa   Deployment/backend   46%/50%   2         5         5          47m
backend-hpa   Deployment/backend   43%/50%   2         5         5          47m
backend-hpa   Deployment/backend   41%/50%   2         5         5          47m
backend-hpa   Deployment/backend   43%/50%   2         5         5          48m
backend-hpa   Deployment/backend   45%/50%   2         5         5          48m
backend-hpa   Deployment/backend   42%/50%   2         5         5          48m
backend-hpa   Deployment/backend   43%/50%   2         5         5          49m
backend-hpa   Deployment/backend   45%/50%   2         5         5          49m
backend-hpa   Deployment/backend   43%/50%   2         5         5          49m
backend-hpa   Deployment/backend   45%/50%   2         5         5          50m
backend-hpa   Deployment/backend   44%/50%   2         5         5          50m
backend-hpa   Deployment/backend   42%/50%   2         5         5          51m
backend-hpa   Deployment/backend   45%/50%   2         5         5          51m
backend-hpa   Deployment/backend   42%/50%   2         5         5          51m
backend-hpa   Deployment/backend   43%/50%   2         5         5          52m
backend-hpa   Deployment/backend   46%/50%   2         5         5          52m
backend-hpa   Deployment/backend   44%/50%   2         5         5          53m
^Cubuntu@ip-172-31-44-60:~/k8s-advanced-devops-app/k8s$ ls 
backend.yaml  configmap.yaml  frontend.yaml  hpa.yaml  ingress.yaml  mysql.yaml  namespace.yaml  secret.yaml
ubuntu@ip-172-31-44-60:~/k8s-advanced-devops-app/k8s$ cd ..
ubuntu@ip-172-31-44-60:~/k8s-advanced-devops-app$ ls
app  k8s
ubuntu@ip-172-31-44-60:~/k8s-advanced-devops-app$ vi readme.md
ubuntu@ip-172-31-44-60:~/k8s-advanced-devops-app$ histroy
histroy: command not found
ubuntu@ip-172-31-44-60:~/k8s-advanced-devops-app$ history
    1  sudo apt update
    2   sudo apt upgrade
    3  ~ sudo apt upgrade
    4  sudo apt upgrade
    5  cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
    6       overlay
    7       br_netfilter
    8        EOF
    9  sudo modprobe overlay
   10  sudo modprobe br_netfilter
   11  cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
   12       net.bridge.bridge-nf-call-iptables  = 1
   13       net.bridge.bridge-nf-call-ip6tables = 1
   14       net.ipv4.ip_forward                 = 1
   15       EOF
   16  sudo sysctl --system
   17  sudo apt-get update -y
   18  sudo apt-get install -y software-properties-common curl apt-transport-https ca-certificates gpg
   19  sudo curl -fsSL https://pkgs.k8s.io/addons:/cri-o:/prerelease:/main/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/cri-o-apt-keyring.gpg
   20  echo "deb [signed-by=/etc/apt/keyrings/cri-o-apt-keyring.gpg] https://pkgs.k8s.io/addons:/cri-o:/prerelease:/main/deb/ /" | sudo tee /etc/apt/sources.list.d/cri-o.list
   21  sudo apt-get install -y cri-o
   22  sudo systemctl daemon-reload
   23  sudo systemctl start crio.service
   24  curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
   25  echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
   26  sudo apt-get update -y
   27  sudo apt-get install -y kubelet="1.29.0-*" kubectl="1.29.0-*" kubeadm="1.29.0-*"
   28  sudo apt-get update -y
   29  sudo systemctl enable --now kubelet
   30  sudo systemctl start kubelet
   31  sudo kubeadm init
   32  sudo sysctl -w net.ipv4.ip_forward=1
   33  sudo nano /etc/sysctl.conf
   34  sudo sysctl -p
   35  cat /proc/sys/net/ipv4/ip_forward
   36  sudo kubeadm init
   37  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
   38  sudo chown $(id -u):$(id -g) $HOME/.kube/config
   39  kubectl get nodes
   40  kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
   41  kubectl get nodes
   42  kubectl create deployment nginx-deployment --image=nginx
   43  kubectl get deployments
   44  kubectl get pods
   45  kubectl get pods -o wide
   46  kubectl expose deployment nginx-deployment --type=NodePort --port=80
   47  kubectl get svc
   48  alias k='kubectl'
   49  k get nodes
   50  k get deploy
   51  k get deploy -o wide
   52  k get pods -o wide
   53  k describe nginx-deployment-6d6565499c-5nfgm
   54  k describe pod nginx-deployment-6d6565499c-5nfgm
   55  k get pods -o wide
   56  curl http://13.206.144.122
   57  curl http://13.206.144.122:80
   58  curl 13.206.144.122
   59  k get svc
   60  curl 13.206.144.122:30427
   61  k get deploy
   62  k rm nginx-deployment
   63  k delete deploy nginx-deployment
   64  k get deploy
   65  vi empty-exa.yml
   66  k apply -f empty-exa.yml 
   67  k get pods
   68  k get pods -o wide
   69  k describe pod test-pd
   70  k get pods -o wide
   71  vi empty-exa.yml
   72  k get pods
   73  k delete pod test-pd 
   74  k get pods
   75  k apply -f empty-exa.yml 
   76  k get pods
   77  k get deploy
   78  k get volume
   79  k get volumes
   80  k exec -it test-pd -c test-container -- sh
   81  k get pods
   82  vi empty-exa.yml 
   83  k apply -f empty-exa.yml 
   84  k get pods
   85  k delete pod test-pd
   86  k get pods
   87  k apply -f empty-exa.yml 
   88  k get pods
   89  k exec -it test-pd - sh
   90  k exec -it test-pd  sh
   91  vi empty-exa.yml 
   92  k exec -it test-pd -c test-2t-container - sh
   93  k exec -it test-pd -c test-2t-container sh
   94  k exec -it test-pd -c test-2t-container -- bash
   95  vi empty-exa.yml 
   96  k apply -f empty-exa.yml 
   97  k get pods
   98  k delete pod test-pd
   99  k get pods
  100  k apply -f empty-exa.yml 
  101  k get pods
  102  k exec -it test-pd -c test-2t-container -- bash
  103  vi empty-exa.yml 
  104  k exec -it test-pd -c test-1-container -- bash
  105  vi empty-exa.yml 
  106  k get pods
  107  k delete test-pd
  108  k apply -f empty-exa.yml 
  109  k get pods 
  110  k exec -it test-pd -c test-1-container -- bash
  111  k apply -f empty-exa.yml 
  112  k get pods
  113  k exec -it test-pd -c test-1-container sh
  114  kubectl exec -it test-pd -c test-1-container -- sh
  115  kubectl delete pod test-pd
  116  kubectl apply -f empty-exa.yml
  117  kubectl get pod test-pd -o jsonpath="{.spec.containers[*].name}"
  118  kubectl exec -it test-pd -c test-1-container -- sh
  119  kubectl exec -it test-pd -c test-2t-container -- sh
  120  ls
  121  vi empty-exa.yml 
  122  k ststus
  123  alias k='kubectl'
  124  k ststus
  125  k status
  126  k get nodes
  127  k get pods
  128  vi empty-exa.yml 
  129  k delete pod test-pd
  130  k get pods
  131  k apply -f empty-exa.yml 
  132  k get pods
  133  watch -o o.1 k get pods
  134  watch  k get pods
  135  watch  kubectl get pods
  136  k describe pod empty-exa.yml 
  137  k describe pods empty-exa.yml 
  138  k describe pod empty-exa.yml 
  139  k get pod
  140  k describe pod test-pd
  141  vi empty-exa.yml 
  142  k get pod
  143  k delete pod test-pd
  144  k apply -f empty-exa.yml 
  145  k get pod
  146  k exec -it test-pd -c test-1-container - sh
  147  k exec -it test-pd -c test-1-container - shell
  148  k exec -it test-pd -c test-1-container -- /bin/bash
  149  ls
  150  k exec -it test-pd -c test-1-container -- /bin/bash
  151  k get pods
  152  k delete pod test-pd
  153  pwd
  154  ls
  155  mkdir -p /data/foo
  156  sudo mkdir -p /data/foo
  157  ls  /data/foo
  158  ls
  159  vi host_path.yml
  160  k apply -f host_path.yml 
  161  k get pods
  162  watch k get pods
  163  k get pods
  164  k status pod
  165  k status pods
  166  k status --help
  167  k status pods
  168  k get pods
  169  kubectl describe pod hostpath-example-linux
  170  kubectl describe pod hostpath-example-linux | failed
  171  kubectl describe pod hostpath-example-linux
  172  ls -ld /data/foo
  173  k get pod -o wide
  174  ip a
  175  k get pod -o wide
  176  k get pods
  177  k delete pod hostpath-example-linux
  178  k get pods
  179  k apply -f host_path.yml 
  180  k get pods
  181  k get pods -o wide
  182  vi host_path.yml 
  183  k get pods
  184  k delete pod hostpath-example-linux
  185  k apply -f host_path.yml 
  186  k get pods -o wide
  187  vi host_path.yml 
  188  k delete pod hostpath-example-linux
  189  k apply -f host_path.yml 
  190  k get pods -o wide
  191  k exec -it host_path.yml -- /bin/bash
  192  k exec -it hostpath-example-linux -- /bin/bash
  193  ls
  194  vi host_path.yml 
  195  k get pods
  196  k delete pod hostpath-example-linux
  197  k get pods
  198  k delete pod hostpath-example-linux
  199  k get pods
  200  k apply -f host_path.yml 
  201  k get pods
  202  k exec -it hostpath-example-linux -- /bin/bash
  203  k get pods
  204  k delete pod hostpath-example-linux
  205  k get pods
  206  k apply -f host_path.yml 
  207  k get pods
  208  k exec -it hostpath-example-linux -- /bin/bash
  209  pwd
  210  k get pod -o wide
  211  k status
  212  alias k = 'kubectl'
  213  alias k='kubectl'
  214  k status
  215  kubectl status
  216  k get nodes
  217  k get pods
  218  vi persistent_vol.yml
  219  ls
  220  k apply -f persistent_vol.yml 
  221  vi persistent_vol.yml
  222  k apply -f persistent_vol.yml 
  223  vi persistent_vol.yml
  224  k apply -f persistent_vol.yml 
  225  k get pv
  226  vi pvc.yml
  227  k get pvc
  228  k apply -f pvc.yml 
  229  k get pvc
  230  k get pv
  231  vi pod.yml
  232  k apply -f pod.yml 
  233  k get pods
  234  k describe pod pod-with-block-volume
  235  ls
  236  vi po
  237  vi pod.yml 
  238  k get pods
  239  k  delete pod pod-with-block-volume
  240  k  delete pod hostpath-example-linux
  241  k get pods
  242  k apply -f pod.yml 
  243  k get pods
  244  cat pod.yml 
  245  k get pvc
  246  k get pv
  247  kubectl describe pod pod-with-block-volume
  248  kubectl get pods -A | grep ebs
  249  kubectl apply -k "github.com/kubernetes-sigs/aws-ebs-csi-driver/deploy/kubernetes/overlays/stable/?ref=release-1.28"
  250  kubectl get pods -A | grep ebs
  251  kubectl apply -k "github.com/kubernetes-sigs/aws-ebs-csi-driver/deploy/kubernetes/overlays/stable/?ref=release-1.28"
  252  kubectl get pods -A | grep ebs
  253  k get pods
  254  kubectl describe pod pod-with-block-volume
  255  ls
  256  vi pvc.yml 
  257  vi persistent_vol.yml 
  258  k get pods
  259  k describe pod pod-with-block-volume
  260  k get pods
  261  k delete pod pod-with-block-volume 
  262  k get pods
  263  k apply pod.yml 
  264  k get pods
  265  k apply -f pod.yml 
  266  k get pods
  267  kubectl delete pod pod-with-block-volume
  268  kubectl apply -f pod.yml
  269  k get pods
  270  k describe pod pod-with-block-volume 
  271  aws ec2 describe-volumes --volume-ids vol-083f0254a09053953
  272  kubectl get nodes -o wide
  273  curl http://169.254.169.254/latest/meta-data/iam/info
  274  i-0e27dec24f6595b13
  275  sudo apt update
  276  kubectl get nodes
  277  mkdir k8s-advanced-devops-app
  278  ls
  279  cd k8s-advanced-devops-app
  280  ls
  281  mkdir app/
  282  cd ..
  283  cd k8s-advanced-devops-app
  284  mkdir k8s/
  285  ls
  286  cd app
  287  mkdir backend/
  288  mkdir frontend/
  289  ls
  290  cd backend
  291  app.js
  292  vi app.js
  293  vi Dockerfile
  294  cd ..
  295  cd frontend/
  296  vi index.ht
  297  vi Dockerfile
  298  cd ..
  299  ls
  300  cd k8s 
  301  vi namespace.yaml
  302  vi  configmap.yaml
  303  vi secret.yaml
  304  vi mysql.yaml
  305  vi backend.yaml
  306  vi frontend.yaml
  307  vi ingress.yaml
  308  vi hpa.yaml
  309  cd ..
  310  ls
  311  tree
  312  sudo apt  install tree 
  313  tree
  314  docker build -t sarikakalsait/backend ./backend
  315  sudo apt  install docker.io
  316  docker build -t sarikakalsait/backend ./backend
  317  ls
  318  sudo docker ps
  319  cd app
  320  ls
  321  cd backend
  322  ls
  323  sudo docker build -t backend .
  324  sudo docker images
  325  sudo docker tag sarikakalsait/backend:latest 
  326  sudo docker tag backend:latest sarikakalsait/backend:latest 
  327  sudo docker push sarikakalsait/backend:latest 
  328  sudo docker login -u sarikakalsait
  329  sudo docker push sarikakalsait/backend:latest 
  330  cd ..
  331  ls
  332  cd frontend/
  333  ls
  334  sudo docker build -t frontend .
  335  sudo docker tag frontend:latest sarikakalsait/frontend:latest 
  336  sudo docker push sarikakalsait/front:latest 
  337  sudo docker push sarikakalsait/frontend:latest 
  338  cd ..
  339  ls
  340  cd ..
  341  docker images
  342  sudo docker ps
  343  sudo docker images
  344  kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
  345  ls
  346  cd k8s
  347  ls
  348  vi backend.yaml
  349  vi frontend.yaml 
  350  ls
  351  kubectl apply -f
  352  kubectl apply -f namespace.yaml 
  353  kubectl apply -f configmap.yaml 
  354  kubectl apply -f secret.yaml 
  355  kubectl apply -f mysql.yaml 
  356  kubectl apply -f k8s/backend.yaml
  357  kubectl apply -f backend.yaml 
  358  kubectl apply -f frontend.yaml 
  359  kubectl apply -f ingress.yaml 
  360  kubectl apply -f hpa.yaml 
  361  kubectl get all -n devops
  362  kubectl get pods -o wide -n devops
  363  kubectl get ns
  364  kubectl get configmap -n devops
  365  kubectl describe configmap app-config -n devops
  366  kubectl get pods -o wide -n devops
  367  kubectl exec -it backend-668f7d8f88-5kgxg /bin/bash
  368  kubectl exec -it backend-668f7d8f88-5kgxg /bin/bash
  369  kubectl exec -it backend-668f7d8f88-5kgxg /bin/bash -n devops
  370  exit
  371  kubectl get pods -o wide -n devops
  372  kubectl exec -it backend-668f7d8f88-5kgxg /bin/bash -n devops
  373  kubectl get secret -n devops
  374  kubectl describe secret app-secret -n devops
  375  echo cm9vdA== | base64 --decode
  376  echo cGFzc3dvcmQ= | base64 --decode
  377  exit
  378  echo cm9vdA== | base64 --decode
  379  echo cGFzc3dvcmQ= | base64 --decode
  380  kubectl get pods -n devops
  381  kubectl logs  mysql-54b65568b9-5tpzs -n devops
  382  kubectl exec -it mysql-54b65568b9-5tpzs -n devops -- mysql -uroot -ppassword
  383  curl http://2.66.37.249:3000/
  384  kubectl get pods -n devops
  385  kubectl get pods -n devops -o wide
  386  curl http://3.110.120.93:3000/
  387  kubectl get ingress -n devops
  388  kubectl describe ingress app-ingress -n devops
  389  kubectl port-forward svc/backend 3000:3000 -n devops
  390  curl http://localhost:3000
  391  curl http://2.66.37.249:3000/
  392  curl http://172.31.47.238:3000/
  393  kubectl get ingress
  394  kubectl get ingress -n devops
  395  kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
  396  kubectl get pods -n ingress-nginx
  397  kubectl get ingress -n devops
  398  sudo nano /etc/hosts
  399  clear
  400  kubectl get hpa -n devops
  401  kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
  402  kubectl get pods -n kube-system | grep metrics
  403  kubectl edit deployment metrics-server -n kube-system
  404  kubectl delete pod -n kube-system -l k8s-app=metrics-server
  405  kubectl get pods -n kube-system | grep metrics
  406  kubectl get hpa -n devops
  407  kubectl get pods -n devops -o wide
  408  kubectl top nodes
  409  kubectl top pods -n devops
  410  kubectl delete pod -n kube-system -l k8s-app=metrics-server
  411  kubectl top nodes
  412  kubectl top pods -n devops
  413  kubectl logs -n kube-system -l k8s-app=metrics-server
  414  netstat -tulnp | grep 10250
  415  sudo apt install net-tools
  416  netstat -tulnp | grep 10250
  417* 
  418  kubectl top pods -n devops
  419  clear
  420  kubectl top nodes
  421  kubectl delete hpa backend-hpa -n devops
  422  kubectl apply -f hpa.yaml
  423  ls
  424  cd k8s-advanced-devops-app
  425  ls
  426  cd k8s
  427  ls
  428  kubectl apply -f hpa.yaml
  429  kubectl top nodes
  430  kubectl get hpa -n devops
  431  kubectl run load-test --image=busybox -n devops -- /bin/sh -c "while true; do wget -q -O- http://backend:3000; done"
  432  kubectl get hpa -n devops -w
  433  kubectl get nodes -o wide
  434  kubectl delete pod -n kube-system -l k8s-app=metrics-server
  435  kubectl exec -n kube-system -it deploy/metrics-server -- wget -qO- https://172.31.44.60:10250/metrics
  436  kubectl run debug --rm -it --image=busybox --restart=Never -- sh
  437  kubectl top nodes
  438  kubectl get apiservices | grep metrics
  439  kubectl describe apiservice v1beta1.metrics.k8s.io
  440  kubectl edit apiservice v1beta1.metrics.k8s.io
  441  kubectl delete pod -n kube-system -l k8s-app=metrics-server
  442  kubectl top nodes
  443  kubectl top nodes+
  444  kubectl top nodes
  445  kubectl get pods -n kube-system -l k8s-app=metrics-server -o wide
  446  kubectl get hpa -n devops
  447  kubectl edit deployment backend -n devops
  448  kubectl cat deployment backend -n devops
  449  cat deployment backend -n devops
  450  kubectl edit deployment backend -n devops
  451  kubectl get pods -n devops
  452  kubectl top pods -n devops
  453  kubectl get hpa -n devops
  454  kubectl get hpa -n devops -w
  455  kubectl describe hpa backend-hpa -n devops
  456  kubectl top pods -n devops
  457  kubectl edit deployment backend -n devops
  458  kubectl get pods -n devops
  459  nano k8s/backend.yaml
  460  ls 
  461  vi backend.yaml
  462  kubectl apply -f backend.yaml
  463  kubectl rollout restart deployment backend -n devops
  464  kubectl get pods -n devops
  465  kubectl get hpa -n devops
  466  kubectl describe deployment backend -n devops
  467  kubectl get hpa -n devops
  468  kubectl get hpa -n devops -w
  469  ls 
  470  cd ..
  471  ls
  472  vi readme.md
  473  histroy
  474  history
