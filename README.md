"use client";

import Link from "next/link";
import Image from "next/image";
import { 
  ArrowRight, 
  Bitcoin, 
  TrendingUp, 
  Shield, 
  Zap, 
  ChefHat, 
  Clock, 
  Star, 
  Truck,
  Wallet,
  QrCode,
  ExternalLink,
  DollarSign
} from "lucide-react";

export default function Home() {
  const featuredProducts = [
    { 
      name: "사토시 비빔밥", 
      price: "14.9 USDT", 
      desc: "전통 비빔밥의 현대적 재해석", 
      tag: "베스트셀러",
      image: "https://images.unsplash.com/photo-1553163147-621957516919?w=400&h=300&fit=crop"
    },
    { 
      name: "비트코인 불고기 덮밥", 
      price: "16.9 USDT", 
      desc: "프리미엄 한우 불고기", 
      tag: "추천",
      image: "https://images.unsplash.com/photo-1603360946369-dc9bb6258143?w=400&h=300&fit=crop"
    },
    { 
      name: "비트코인 블루 피즈", 
      price: "5.9 USDT", 
      desc: "상쾌한 블루큐라소 음료", 
      tag: "인기",
      image: "https://images.unsplash.com/photo-1551024709-8f23befc6f87?w=400&h=300&fit=crop"
    },
    { 
      name: "이더리움 김치찌개", 
      price: "12.9 USDT", 
      desc: "전통 김치찌개", 
      tag: "인기",
      image: "https://images.unsplash.com/photo-1583224964978-2257b96070d3?w=400&h=300&fit=crop"
    },
    { 
      name: "도지코인 라면", 
      price: "8.9 USDT", 
      desc: "매콤한 라면", 
      tag: "추천",
      image: "https://images.unsplash.com/photo-1569718212165-3a8278d5f624?w=400&h=300&fit=crop"
    },
    { 
      name: "리플 만두", 
      price: "10.9 USDT", 
      desc: "수제 만두", 
      tag: "베스트셀러",
     
```
netlify link
```

4. Then, run the Next.js development server via Netlify CLI:

```
netlify dev
```

If your browser doesn't navigate to the site automatically, visit [localhost:8888](http://localhost:8888).

## Resources

- Check out the [Next.js on Netlify docs](https://docs.netlify.com/frameworks/next-js/overview/)
