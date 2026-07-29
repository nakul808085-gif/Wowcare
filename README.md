import React, { useState } from 'react';
import { 
  Scissors, 
  Sparkles, 
  MapPin, 
  Phone, 
  Clock, 
  Instagram, 
  Facebook, 
  Star, 
  Menu, 
  X, 
  Heart,
  ChevronRight
} from 'lucide-react';

export default function App() {
  const [isMenuOpen, setIsMenuOpen] = useState(false);

  const services = [
    {
      title: "Bridal Makeup",
      description: "Complete bridal packages including pre-wedding skin prep, traditional and contemporary bridal looks.",
      price: "Starts at ₹15,000",
      icon: <Heart className="w-8 h-8 text-rose-500 mb-4" />
    },
    {
      title: "Party & Festive Makeup",
      description: "Stand out at any event with our flawless, long-lasting party makeup customized to your outfit.",
      price: "Starts at ₹3,500",
      icon: <Sparkles className="w-8 h-8 text-rose-500 mb-4" />
    },
    {
      title: "Hair Styling",
      description: "From elegant updos to glamorous waves, our experts create the perfect hairstyle for your occasion.",
      price: "Starts at ₹1,500",
      icon: <Scissors className="w-8 h-8 text-rose-500 mb-4" />
    }
  ];

  return (
    <div className="min-h-screen bg-neutral-50 font-sans text-neutral-800">
      
      {/* Navigation */}
      <nav className="fixed w-full bg-white/90 backdrop-blur-md shadow-sm z-50">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="flex justify-between items-center h-20">
            {/* Logo */}
            <div className="flex items-center gap-2">
              <Sparkles className="w-8 h-8 text-rose-500" />
              <span className="text-2xl font-serif font-bold text-neutral-900 tracking-wide">
                Wow<span className="text-rose-500 font-light">care</span>
              </span>
            </div>

            {/* Desktop Menu */}
            <div className="hidden md:flex items-center space-x-8">
              <a href="#home" className="text-neutral-600 hover:text-rose-500 transition-colors">Home</a>
              <a href="#about" className="text-neutral-600 hover:text-rose-500 transition-colors">Meet the Owner</a>
              <a href="#services" className="text-neutral-600 hover:text-rose-500 transition-colors">Services</a>
              <a href="#contact" className="text-neutral-600 hover:text-rose-500 transition-colors">Contact</a>
              <button className="bg-rose-500 hover:bg-rose-600 text-white px-6 py-2.5 rounded-full font-medium transition-all shadow-md shadow-rose-200">
                Book Appointment
              </button>
            </div>

            {/* Mobile Menu Button */}
            <div className="md:hidden flex items-center">
              <button 
                onClick={() => setIsMenuOpen(!isMenuOpen)}
                className="text-neutral-600 hover:text-rose-500 focus:outline-none"
              >
                {isMenuOpen ? <X className="w-7 h-7" /> : <Menu className="w-7 h-7" />}
              </button>
            </div>
          </div>
        </div>

        {/* Mobile Menu */}
        {isMenuOpen && (
          <div className="md:hidden bg-white border-t border-neutral-100 px-4 pt-2 pb-4 space-y-1 shadow-lg">
            <a href="#home" className="block px-3 py-2 text-base font-medium text-neutral-700 hover:text-rose-500 hover:bg-rose-50 rounded-md">Home</a>
            <a href="#about" className="block px-3 py-2 text-base font-medium text-neutral-700 hover:text-rose-500 hover:bg-rose-50 rounded-md">Meet the Owner</a>
            <a href="#services" className="block px-3 py-2 text-base font-medium text-neutral-700 hover:text-rose-500 hover:bg-rose-50 rounded-md">Services</a>
            <a href="#contact" className="block px-3 py-2 text-base font-medium text-neutral-700 hover:text-rose-500 hover:bg-rose-50 rounded-md">Contact</a>
            <button className="w-full text-center mt-4 bg-rose-500 hover:bg-rose-600 text-white px-6 py-3 rounded-full font-medium transition-all">
              Book Appointment
            </button>
          </div>
        )}
      </nav>

      {/* Hero Section */}
      <section id="home" className="relative pt-32 pb-20 lg:pt-48 lg:pb-32 overflow-hidden bg-rose-50/50">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div className="text-center max-w-3xl mx-auto">
            <span className="text-rose-500 font-semibold tracking-wider uppercase text-sm mb-4 block">
              Welcome to Arsikere's Premier Salon
            </span>
            <h1 className="text-5xl md:text-6xl font-serif font-bold text-neutral-900 mb-6 leading-tight">
              Enhance Your <br/>
              <span className="text-rose-500 italic">Natural Beauty</span>
            </h1>
            <p className="text-lg text-neutral-600 mb-10 leading-relaxed max-w-2xl mx-auto">
              Step into a world of luxury and elegance. We specialize in stunning bridal transformations, glamorous party looks, and personalized beauty treatments that make you shine from the inside out.
            </p>
            <div className="flex flex-col sm:flex-row justify-center gap-4">
              <button className="bg-rose-500 hover:bg-rose-600 text-white px-8 py-4 rounded-full font-medium text-lg transition-all shadow-lg shadow-rose-200 flex items-center justify-center gap-2">
                Book Your Session <ChevronRight className="w-5 h-5" />
              </button>
              <button className="bg-white hover:bg-neutral-50 text-neutral-800 border border-neutral-200 px-8 py-4 rounded-full font-medium text-lg transition-all shadow-sm">
                View Services
              </button>
            </div>
          </div>
        </div>
        
        {/* Decorative background elements */}
        <div className="absolute top-20 left-0 w-64 h-64 bg-rose-200 rounded-full mix-blend-multiply filter blur-3xl opacity-30 animate-blob"></div>
        <div className="absolute top-40 right-0 w-72 h-72 bg-pink-200 rounded-full mix-blend-multiply filter blur-3xl opacity-30 animate-blob animation-delay-2000"></div>
      </section>

      {/* Meet the Owner Section */}
      <section id="about" className="py-20 bg-white">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="flex flex-col lg:flex-row items-center gap-16">
            
            {/* Owner Image */}
            <div className="w-full lg:w-1/2 relative">
              <div className="absolute -inset-4 bg-rose-100 rounded-[2rem] transform rotate-3 -z-10"></div>
              <img 
                src="1000125625.jpg" 
                alt="Reena Naik - Wowcare Salon Owner" 
                className="w-full h-auto object-cover rounded-3xl shadow-2xl border-4 border-white"
              />
              {/* Floating Badge */}
              <div className="absolute -bottom-6 -right-6 bg-white p-4 rounded-2xl shadow-xl border border-rose-50 flex items-center gap-4">
                <div className="bg-rose-100 p-3 rounded-full">
                  <Star className="w-6 h-6 text-rose-500 fill-rose-500" />
                </div>
                <div>
                  <p className="font-bold text-neutral-900">Reena Naik</p>
                  <p className="text-sm text-neutral-500">Lead Artist</p>
                </div>
              </div>
            </div>

            {/* Owner Details */}
            <div className="w-full lg:w-1/2">
              <h3 className="text-rose-500 font-semibold tracking-wider uppercase text-sm mb-2 block">
                Lead Artist & Founder
              </h3>
              <h2 className="text-4xl font-serif font-bold text-neutral-900 mb-6">
                Meet <span className="text-rose-500">Reena Naik</span>
              </h2>
              <h4 className="text-xl font-medium text-neutral-700 mb-4">
                Passionate about bringing out your inner glow.
              </h4>
              <p className="text-neutral-600 mb-6 leading-relaxed">
                Welcome to Wowcare! I am Reena, and I believe that makeup is not just about changing how you look, but enhancing who you already are. With a deep love for rich cultural traditions and modern aesthetics, I specialize in creating timeless looks for your most cherished moments.
              </p>
              <p className="text-neutral-600 mb-8 leading-relaxed">
                Whether you're getting ready for your big wedding day, a festive family gathering, or a glamorous evening out, my team and I are dedicated to making you feel comfortable, radiant, and absolutely beautiful. Your smile when you look in the mirror is our greatest reward.
              </p>
              
              <div className="grid grid-cols-2 gap-6 mb-8">
                <div>
                  <h4 className="font-bold text-3xl text-rose-500 mb-1">500+</h4>
                  <p className="text-sm text-neutral-500 font-medium uppercase tracking-wide">Happy Brides</p>
                </div>
                <div>
                  <h4 className="font-bold text-3xl text-rose-500 mb-1">100%</h4>
                  <p className="text-sm text-neutral-500 font-medium uppercase tracking-wide">Satisfaction</p>
                </div>
              </div>
              
              <img src="https://upload.wikimedia.org/wikipedia/commons/f/fa/Signature_of_John_Hancock.svg" alt="Signature" className="h-12 opacity-50" />
            </div>

          </div>
        </div>
      </section>

      {/* Services Section */}
      <section id="services" className="py-20 bg-rose-50/30">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="text-center mb-16">
            <h2 className="text-4xl font-serif font-bold text-neutral-900 mb-4">Our Premium <span className="text-rose-500">Services</span></h2>
            <p className="text-neutral-600 max-w-2xl mx-auto">Discover our range of professional beauty services tailored to make you look and feel extraordinary.</p>
          </div>

          <div className="grid md:grid-cols-3 gap-8">
            {services.map((service, index) => (
              <div key={index} className="bg-white rounded-2xl p-8 shadow-sm hover:shadow-xl transition-shadow duration-300 border border-neutral-100 group">
                <div className="bg-rose-50 w-16 h-16 rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform duration-300">
                  {service.icon}
                </div>
                <h3 className="text-xl font-bold text-neutral-900 mb-3">{service.title}</h3>
                <p className="text-neutral-600 mb-6 leading-relaxed min-h-[80px]">
                  {service.description}
                </p>
                <div className="pt-4 border-t border-neutral-100 flex justify-between items-center">
                  <span className="font-semibold text-rose-500">{service.price}</span>
                  <button className="text-neutral-400 hover:text-rose-500 transition-colors">
                    <ChevronRight className="w-6 h-6" />
                  </button>
                </div>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Contact & Footer Section */}
      <footer id="contact" className="bg-neutral-900 text-neutral-300 py-16">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="grid md:grid-cols-3 gap-12 lg:gap-24">
            
            {/* Brand */}
            <div>
              <div className="flex items-center gap-2 mb-6">
                <Sparkles className="w-8 h-8 text-rose-400" />
                <span className="text-2xl font-serif font-bold text-white tracking-wide">
                  Wow<span className="text-rose-400 font-light">care</span>
                </span>
              </div>
              <p className="mb-6 leading-relaxed">
                Your premier destination for professional makeup and hair styling. Bringing out your natural radiance for every special occasion.
              </p>
              <div className="flex space-x-4">
                <a href="#" className="w-10 h-10 rounded-full bg-neutral-800 flex items-center justify-center hover:bg-rose-500 transition-colors text-white">
                  <Instagram className="w-5 h-5" />
                </a>
                <a href="#" className="w-10 h-10 rounded-full bg-neutral-800 flex items-center justify-center hover:bg-rose-500 transition-colors text-white">
                  <Facebook className="w-5 h-5" />
                </a>
              </div>
            </div>

            {/* Contact Info */}
            <div>
              <h4 className="text-white text-lg font-bold mb-6">Contact Us</h4>
              <ul className="space-y-4">
                <li className="flex items-start gap-4">
                  <MapPin className="w-6 h-6 text-rose-400 shrink-0" />
                  <span>Shashi priya nilaya, Behind Court, Mini Vidhan soudha extension Shrinagar, Arsikere</span>
                </li>
                <li className="flex items-center gap-4">
                  <Phone className="w-5 h-5 text-rose-400 shrink-0" />
                  <span>+91 9886263198</span>
                </li>
                <li className="flex items-center gap-4">
                  <Clock className="w-5 h-5 text-rose-400 shrink-0" />
                  <span>Mon - Sun: 10:00 AM - 8:00 PM</span>
                </li>
              </ul>
            </div>

            {/* Quick Links */}
            <div>
              <h4 className="text-white text-lg font-bold mb-6">Quick Links</h4>
              <ul className="space-y-3">
                <li><a href="#home" className="hover:text-rose-400 transition-colors">Home</a></li>
                <li><a href="#about" className="hover:text-rose-400 transition-colors">About Reena Naik</a></li>
                <li><a href="#services" className="hover:text-rose-400 transition-colors">Bridal Services</a></li>
                <li><a href="#services" className="hover:text-rose-400 transition-colors">Party Makeup</a></li>
                <li><a href="#contact" className="hover:text-rose-400 transition-colors">Book an Appointment</a></li>
              </ul>
            </div>

          </div>

          <div className="border-t border-neutral-800 mt-16 pt-8 text-center text-sm">
            <p>&copy; {new Date().getFullYear()} Wowcare Salon by Reena Naik. All rights reserved.</p>
          </div>
        </div>
      </footer>

    </div>
  );
}



